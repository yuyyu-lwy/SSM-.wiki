1.配置maven
（1）maven->conf->setings文件夹
（2）mirror节点添加，加载资源时在阿里云下载，速度会比较快
    <mirror>
      <id>nexus-aliyun</id>
      <mirrorOf>central</mirrorOf>
      <name>Nexus aliyun</name>
      <url>http://maven.aliyun.com/nexus/content/groups/public</url>
    </mirror>
 （3）配置本地仓库的位置
      <localRepository>替换自己的地址</localRepository>
     
2.maven特性
（1）依赖管理（jar包依赖，工程间的依赖，继承父子，聚合模块）
（2）工程类型（war包项目即web工程，打包成jar包项目，pom工程）