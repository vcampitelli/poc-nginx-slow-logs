# PoC para checagem de requisições lentas no nginx

Essa é uma PoC para logar requisições que demorarem mais que X segundos via `access_log` do nginx

## Execução

1. Clone este repositório
    ```shell
    git clone git@github.com:vcampitelli/poc-nginx-slow-logs.git
    ```
2. Inicialize os _containers_
    ```shell
    docker compose up -d
    ```
3. Acompanhe os logs de requisições lentas
    ```shell
    docker compose exec nginx tail -f /var/log/nginx/app-slow.log
    ```
4. Abra outro terminal e faça requisições
    ```shell
    while true; do curl localhost:8000; done
    ```

## Explicação

O nginx irá logar no arquivo `/var/log/nginx/app-slow.log` requisições cuja variável [`$upstream_response_time`](https://nginx.org/en/docs/http/ngx_http_upstream_module.html#var_upstream_response_time) não case com a RegEx `~^[01234]\.[0-9]+` (ou seja, requisições que comecem com números maiores que 5).
