# Roteiro do video final - 12 minutos

## 0:00 - 1:00 | Introducao

- Apresentar o projeto: Memorias - Anuario Digital.
- Problema: preservar historico, eventos, fotos e perfis de uma turma em formato digital.
- Equipe e papeis: frontend, backend, banco e integracao.
- Objetivo do MVP: API REST em Go para alunos, eventos, fotos e autenticacao admin.

## 1:00 - 3:30 | Demonstracao publica do MVP

Mostrar chamadas GET:

```bash
curl http://localhost:8080/health
curl http://localhost:8080/api/v1/alunos
curl http://localhost:8080/api/v1/alunos/1
curl http://localhost:8080/api/v1/alunos/1/fotos
curl http://localhost:8080/api/v1/eventos
```

Pontos para narrar:

- CRUD persistido em PostgreSQL via camada `PostgresStore`.
- Relacionamento `alunos 1:N fotos` no endpoint `/api/v1/alunos/{id}` com fotos aninhadas.
- Tratamento de erro: testar `/api/v1/alunos/999` e explicar retorno 404 em JSON.

## 3:30 - 5:30 | Login, JWT e refresh token

Login:

```bash
curl -X POST http://localhost:8080/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d "{\"usuario\":\"admin\",\"senha\":\"admin123\"}"
```

Mostrar resposta:

- `access_token`
- `refresh_token`
- `token_type: Bearer`
- `expires_in`

Refresh com rotacao:

```bash
curl -X POST http://localhost:8080/api/v1/auth/refresh \
  -H "Content-Type: application/json" \
  -d "{\"refresh_token\":\"COLE_O_REFRESH_TOKEN\"}"
```

Narrar que o refresh antigo e revogado e um novo refresh token e emitido.

## 5:30 - 7:00 | Rotas protegidas e autorizacao

Tentar criar aluno sem token:

```bash
curl -X POST http://localhost:8080/api/v1/alunos \
  -H "Content-Type: application/json" \
  -d "{\"nome\":\"Aluno Teste\",\"foto\":\"https://example.com/foto.jpg\",\"turma\":\"2026.1\"}"
```

Depois repetir com token:

```bash
curl -X POST http://localhost:8080/api/v1/alunos \
  -H "Authorization: Bearer COLE_O_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"nome\":\"Aluno Teste\",\"foto\":\"https://example.com/foto.jpg\",\"turma\":\"2026.1\"}"
```

Mostrar tambem `PUT` e `DELETE` rapidamente, explicando que escrita exige papel `admin`.

## 7:00 - 8:30 | OWASP e resiliencia

Apontar no codigo:

- `interno/middleware/security.go`: headers de seguranca.
- `interno/middleware/ratelimit.go`: rate limiting em login/refresh.
- `interno/model/modelo.go`: validacao e sanitizacao de entradas.
- `interno/controller/helpers.go`: limite de corpo JSON e rejeicao de campos desconhecidos.

Demonstrar erro de validacao:

```bash
curl -X POST http://localhost:8080/api/v1/alunos \
  -H "Authorization: Bearer COLE_O_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"nome\":\"AB\",\"foto\":\"javascript:alert(1)\",\"turma\":\"2026.1\"}"
```

## 8:30 - 10:00 | Arquitetura e codigo

Mostrar arquivos:

- `cmd/api/main.go`: roteador, middlewares, Postgres e configuracao.
- `interno/controller`: handlers HTTP.
- `interno/repository`: interface `Store`, memoria para testes, Postgres para runtime.
- `interno/db/schema.sql` e `interno/db/query.sql`: schema e queries sqlc.
- `.github/workflows/testes.yml`: CI com PostgreSQL 16.

Narrar decisao tecnica:

- Go + Chi por simplicidade e middlewares.
- sqlc porque mantem SQL explicito com funcoes tipadas.
- JWT curto + refresh rotativo para separar sessao curta de renovacao.
- Repositorio por interface para testes rapidos sem depender de banco local.

## 10:00 - 11:00 | Testes e CI

Rodar:

```bash
go test ./... -v -count=1
```

Pontos:

- Mais de 10 testes automatizados.
- Cobertura de auth, controllers, middlewares, repositorio em memoria e integracao Postgres no CI.
- Pipeline sobe PostgreSQL via service container.

## 11:00 - 12:00 | Conclusao e reflexao

- Aprendizados: autenticar API com JWT, separar responsabilidades, tratar erros, validar entradas e automatizar testes.
- O que faria diferente: adicionar migrations versionadas com ferramenta dedicada, logs estruturados, refresh token por dispositivo, e documentacao OpenAPI/Swagger.
- Encerrar mostrando os links que serao enviados no SIGAA: repositorio GitHub e video acessivel.
