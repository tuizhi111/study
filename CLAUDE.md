# CLAUDE.md

本文件为 Claude Code (claude.ai/code) 提供在此代码库中工作的指导。

## 构建与运行

```bash
./mvnw spring-boot:run        # 运行应用
./mvnw test                   # 运行所有测试
./mvnw test -Dtest=ClassName  # 运行单个测试类
./mvnw package                # 构建 JAR
```

## 技术栈

- Spring Boot 2.7.18
- Java 8
- Maven (包含 wrapper)
- Lombok (已启用注解处理)
- spring-boot-starter-web

## 项目结构

标准 Maven 布局：
- `src/main/java/` — Java 源码
- `src/main/resources/` — 配置文件 (application.yml)
- `src/test/java/` — 测试代码

入口类: `com.local.study.StudyApplication`

## 开发规范

<!--
示例规范（取消注释即可启用）：
- Controller 层返回统一 Result<T> 包装
- Service 层以 Service 结尾命名
- Mapper 层以 Mapper 结尾命名
- 数据库表统一使用下划线命名，对应实体使用驼峰
-->