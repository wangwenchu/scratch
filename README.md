# scratch

零碎文件存放仓。

## spring-boot-devtools 2.6.7 离线包

`spring-boot-devtools-2.6.7-offline.zip` 内含完整 Maven 目录结构：

```
org/springframework/boot/spring-boot-devtools/2.6.7/
    spring-boot-devtools-2.6.7.jar
    spring-boot-devtools-2.6.7.pom
```

来源：阿里云 Maven 镜像（`https://maven.aliyun.com/repository/public`），官方包，未改动。
依赖仅 `spring-boot:2.6.7` 与 `spring-boot-autoconfigure:2.6.7`，无额外传递依赖。

### 使用方式

解压到 Maven 本地仓库根目录（如 `%USERPROFILE%\.m2\repository`），然后在 IDEA 中
勾选 **Work offline** → **Reload All Maven Projects** 即可。
