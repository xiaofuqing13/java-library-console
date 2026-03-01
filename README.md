# Java 图书馆管理系统（控制台版）

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=Java&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-Repo-181717?style=flat-square&logo=github)


学习 Java 面向对象编程时，最经典的练手项目之一就是图书馆管理系统。本项目用纯 Java 实现了一个控制台交互的图书管理程序，通过接口、继承、多态等 OOP 特性设计了完整的用户角色和操作体系——管理员可以增删查看图书，普通用户可以查找、借阅和归还图书。

## 痛点与目的

- **问题**：Java 初学者学完语法后缺少综合练手项目，接口、继承、多态等概念学了但不会用
- **方案**：用一个完整的图书馆管理系统把 OOP 核心概念串起来——接口定义操作规范、抽象类定义用户角色、不同角色拥有不同的操作菜单
- **效果**：代码结构清晰，每个操作独立封装为一个类，充分体现面向对象设计思想

## 运行效果

![控制台运行界面](images/terminal_output.png)

## 系统角色与功能

### 管理员

| 操作 | 说明 |
|------|------|
| 查找图书 | 按书名查找图书信息 |
| 新增图书 | 添加新书到书架 |
| 删除图书 | 从书架移除图书 |
| 显示图书 | 展示所有图书信息 |
| 退出系统 | 退出程序 |

### 普通用户

| 操作 | 说明 |
|------|------|
| 查找图书 | 按书名查找图书信息 |
| 借阅图书 | 借出一本书 |
| 归还图书 | 归还已借的书 |
| 退出系统 | 退出程序 |

## 使用方法

### 编译运行

```bash
cd src
javac Main.java
java Main
```

程序启动后选择角色（管理员/普通用户），然后根据菜单编号执行对应操作。

## OOP 设计要点

```
IOPeration（接口）
    ├── AddOperation        # 新增图书
    ├── DelOperation        # 删除图书
    ├── FindOperation       # 查找图书
    ├── ShowOperation       # 显示所有图书
    ├── BrrowOperation      # 借阅图书
    ├── ReturnOperation     # 归还图书
    └── ExitOperation       # 退出系统

User（抽象类）
    ├── AdminUser           # 管理员（拥有增删查看权限）
    └── NormalUser          # 普通用户（拥有查找借还权限）

Book + BookList             # 图书模型 + 书架容器
```

## 项目结构

```
src/
├── Main.java               # 程序入口
├── book/
│   ├── Book.java           # 图书类（书名、作者、价格、类型、借阅状态）
│   └── BookList.java       # 书架类（图书数组管理）
├── user/
│   ├── User.java           # 用户抽象类
│   ├── AdminUser.java      # 管理员
│   └── NormalUser.java     # 普通用户
└── opera/
    ├── IOPeration.java     # 操作接口
    ├── AddOperation.java   # 新增操作
    ├── DelOperation.java   # 删除操作
    ├── FindOperation.java  # 查找操作
    ├── ShowOperation.java  # 显示操作
    ├── BrrowOperation.java # 借阅操作
    ├── ReturnOperation.java# 归还操作
    └── ExitOperation.java  # 退出操作
```

## 适用场景

- Java 面向对象编程学习
- 接口、继承、多态综合练习
- 控制台交互程序开发入门

## 技术栈

- Java（纯控制台应用）
- 面向对象设计（接口、继承、多态）

## 许可证

MIT 许可证
