# Desempenho: medições e escolha do algoritmo

> Os números abaixo são de **um** ambiente e servem para **comparar configurações entre si**.
> Repita a medição na sua máquina: os valores absolutos vão mudar.

## Ambiente da medição (29/12/2026)

- Linux, 4 CPUs, Docker 29. NGINX, 3 réplicas PHP-FPM (PHP 8.4), MySQL 8.4 e o `ab` na **mesma** máquina.
- Imagem PHP equivalente à do projeto (PHP-FPM 8.4 em Alpine, OPcache e `pdo_mysql`), montada a partir de outra base.
- Rota `/api/v1/eventos` em HTTPS, 20 requisições em paralelo, 3 rodadas por configuração, depois de um aquecimento.
- O rate limit foi afrouxado **só durante o teste**. Com o limite de 10 req/s, o `ab` mediria respostas `429`.

## Microcache: antes e depois

| Configuração | Requisições/s (mediana) | Menor e maior rodada | Tempo no percentil 50 | Tempo no percentil 95 |
|---|---|---|---|---|
| Sem microcache | 893 | 706 a 912 | 22 ms | 32 ms |
| Com microcache de 10 s | 1.400 | 1.196 a 1.403 | 14 ms | 19 ms |

Com o cache, a API atendeu cerca de **1,6 vez** mais requisições, e quase nenhuma chegou ao PHP e ao MySQL.
O ganho não é maior porque o `ab` abre uma conexão TLS nova a cada requisição, e esse custo não depende do cache.
Numa consulta mais pesada que esta, a diferença tende a crescer.

## Algoritmos de load balancing

Distribuição de 3.000 requisições em 3 réplicas, sem cache:

| Algoritmo | Réplica 1 | Réplica 2 | Réplica 3 | Requisições/s (mediana) |
|---|---|---|---|---|
| Round-robin (padrão) | 1.000 | 1.000 | 1.000 | 944 |
| `least_conn` | 988 | 1.034 | 978 | 893 |
| `ip_hash` | 0 | 0 | 3.000 | 893 |

- **Round-robin** divide igualmente, sem olhar se a réplica está ocupada.
- **`least_conn`** ficou quase igual, porque aqui todas as requisições custam o mesmo. A diferença de velocidade está dentro da variação entre rodadas.
- **`ip_hash`** mandou tudo para uma réplica só: o teste sai de um único IP. O mesmo acontece com muitos usuários atrás do mesmo proxy ou NAT.
- **Pesos** não foram medidos: exigem `server` com nomes diferentes, e aqui as réplicas são do mesmo serviço.

**Escolha: `least_conn`.** Neste teste ele não foi mais rápido, mas protege melhor quando algumas requisições demoram
mais que outras (relatórios, por exemplo). A aplicação não guarda sessão na memória, então não precisa de `ip_hash`.

## Cuidado: keepalive × processos do PHP-FPM

Com `fastcgi_keep_conn on`, cada conexão ociosa guardada pelo NGINX **ocupa um processo do PHP-FPM**.
O valor de `keepalive` vale para **cada processo** do NGINX (em geral, um por CPU).

Com `keepalive 16`, 4 CPUs e `pm.max_children = 10`, o NGINX podia guardar 64 conexões para 30 processos PHP. No teste sem
cache, as requisições passaram a esperar mais de 3 s na fila e o `ab` não terminou 1.000 requisições em 12 s.
Com `keepalive 2`, as mesmas 1.000 terminaram em pouco mais de 1 s.

Regra prática: `processos do NGINX × keepalive` menor que `réplicas × pm.max_children`.

## Como repetir

```bash
docker compose up -d --build --scale app=3
# No template do NGINX, aumente temporariamente o "rate" e o "burst" do rate limit. Depois:
docker compose restart nginx     # "nginx -s reload" não reaplica o template

ab -n 1000 -c 20 https://localhost:8443/api/v1/eventos     # com cache
# comente os dois "include .../cache-api.conf;", reinicie o NGINX e repita: sem cache

# quem atendeu cada requisição:
docker compose logs --no-log-prefix nginx | grep -o 'upstream=[0-9.]*' | sort | uniq -c
```

Sem o `ab` instalado, no Linux: `docker run --rm --network host httpd:2.4-alpine ab ...`.
No Docker Desktop (Windows e macOS), use `https://host.docker.internal:8443/api/v1/eventos` como endereço, sem `--network host`.
Desfaça as mudanças temporárias ao terminar.
