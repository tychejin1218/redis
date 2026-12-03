# redis

Spring Boot에서 Redis를 쓰는 방법을 주제별로 정리한 예제입니다.
폴더마다 독립된 Gradle 프로젝트이고, 자세한 설명은 각 폴더의 README에 있습니다.

| 폴더 | 내용 | 환경 |
|---|---|---|
| [redis-sample-01](redis-sample-01) | RedisTemplate으로 Redis 자료형 다루기 | Spring Boot 3.1 · JDK 17 |
| [redis-sample-02](redis-sample-02) | RedisRepository 설정과 사용 | Spring Boot 3.1 · JDK 17 |
| [redis-pub-sub](redis-pub-sub) | Pub/Sub으로 메시지 발행·구독 | Spring Boot 3.1 · JDK 17 |
| [redis-cluster](redis-cluster) | 클러스터 환경에서 RedisTemplate, StringRedisTemplate 사용 | Spring Boot 3.3 · JDK 17 |
| [jedis-stand-along](jedis-stand-along) | Jedis로 단일 노드 Redis CRUD, JSON 자료형 | Spring Boot 3.3 · JDK 17 |
| [jedis-cluster](jedis-cluster) | Jedis로 클러스터 Redis CRUD, JSON 자료형 | Spring Boot 3.3 · JDK 17 |
| [redisson-lock](redisson-lock) | Redisson 분산 락을 어노테이션과 AOP로 적용 | Spring Boot 3.4 · JDK 21 |

## 실행

Redis는 Docker로 띄웁니다. 클러스터와 Redisson 예제는 각 폴더의 `src/main/resources/compose/docker-compose.yml`을 사용합니다.

```bash
docker run -d --name redis-stack -p 6379:6379 -p 8001:8001 redis/redis-stack:latest
```

각 폴더에서 테스트를 실행해 동작을 확인합니다.

```bash
./gradlew test
```
