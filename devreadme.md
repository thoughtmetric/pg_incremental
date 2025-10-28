
build docker
```
docker build -f Dockerfile.postgres-pgcron-incremental -t my-pg-incremental .
docker run -d --name pg-incremental-test -p 5432:5432 -e POSTGRES_HOST_AUTH_METHOD=trust my-pg-incremental
```

connect
```
psql -h localhost -U postgres -d development

```

tail logs
```
docker logs -f pg-incremental-test
```


rebuild and run oneliner
```
docker stop pg-incremental-test && docker rm pg-incremental-test && docker build -f Dockerfile.postgres-pgcron-incremental -t my-pg-incremental . && docker run -d --name pg-incremental-test -p 5432:5432 -e POSTGRES_HOST_AUTH_METHOD=trust my-pg-incremental
```
