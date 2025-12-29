
# Projeto Nuxt + Postgres 17 (Docker)

Este projeto utiliza Nuxt (template minimal) e Postgres 17 via Docker Compose.

## Como usar com Docker Compose

1. **Suba os containers:**
	```sh
	docker-compose up --build
	```

2. **Acesse o Nuxt:**
	- http://localhost:3000

3. **Banco de Dados Postgres:**
	- Host: `localhost`
	- Porta: `5432`
	- Usuário: `nuxtuser`
	- Senha: `nuxtpass`
	- Banco: `nuxtdb`

---

Veja também a [documentação do Nuxt](https://nuxt.com/docs/getting-started/introduction) para saber mais.


## Setup manual (fora do Docker)

Instale as dependências:

```sh
npm install
```


## Servidor de desenvolvimento

Inicie o servidor de desenvolvimento em `http://localhost:3000`:

```sh
npm run dev
```


## Produção

Para buildar a aplicação para produção:

```sh
npm run build
```

Para pré-visualizar o build de produção localmente:

```sh
npm run preview
```

Consulte a [documentação de deploy do Nuxt](https://nuxt.com/docs/getting-started/deployment) para mais informações.
