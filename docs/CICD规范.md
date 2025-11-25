# Ascend社区CI工程规范

Ascend社区下各项目可以参考下面<a href="#构建方案">构建方案</a>节点描述的方案搭建自己的CI工程，搭建过程需遵守以下要求

## 构建方案
![构建方案](./images/ci-infra.png)

## 第三方开源软件的使用
> 说明：此处的第三方开源软件包含了代码中引用的第三方依赖库（如 python中的numpy, golang中的kubernetes），以及编译构建依赖的第三方开源软件，如gcc cmake等

- 所有在项目中使用到的第三方开源软件需遵从先引入、后使用的原则，具体规范可参考[《Ascend 开源与第三方软件管理规范》](https://gitcode.com/ascend-src-third-party/ascend-third-party-docs/blob/main/%E5%BC%80%E6%BA%90%E4%B8%8E%E7%AC%AC%E4%B8%89%E6%96%B9%E8%BD%AF%E4%BB%B6%E7%AE%A1%E7%90%86%E8%A7%84%E8%8C%83.md)。后续涉及版本升级、退出等动作也需要遵从管理规范中的规定。
- 原则上开源软件的下载需要从第三方开源软件官方平台下载，以便来源有质量和安全保证；不建议使用个人归档的软件，无法保证其代码安全以及合规。

## OS软件依赖
- 本社区构建采用在容器中构建的方式，会使用到镜像，原则上建议从镜像对应OS版本官方提供的源进行安装下载。
- 对于特殊的依赖软件（如无法从官方源中下载、或者有定制化修改等），需要提前评审备案，参考[《Ascend 开源与第三方软件管理规范》](https://gitcode.com/ascend-src-third-party/ascend-third-party-docs/blob/main/%E5%BC%80%E6%BA%90%E4%B8%8E%E7%AC%AC%E4%B8%89%E6%96%B9%E8%BD%AF%E4%BB%B6%E7%AE%A1%E7%90%86%E8%A7%84%E8%8C%83.md)，定制修改的内容需要与依赖软件的代码解耦并做归档管理，在使用时再应用

## 软件编译脚本
业务代码仓库需要提供类似build.sh的入口脚本供CI工程调用，触发软件的编译构建。同时，需要提供编译指导文档，格式为README，方便开发者能够复现构建。

## 门禁检查
为了保证上库代码质量，PR必须配置门禁，门禁检查项可参考《门禁要求》中[2.门禁检查项](https://gitcode.com/Ascend/ci-infra/blob/master/docs/%E9%97%A8%E7%A6%81%E8%A6%81%E6%B1%82.md#2-%E9%97%A8%E7%A6%81%E6%A3%80%E6%9F%A5%E9%A1%B9)章节。

