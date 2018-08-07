# Git log, git diff, git status

## git log

`git log` 用于查看我们往仓库里提交的日志，查看是谁提交，什么时间提交，提交了什么

``` git
  git log  //显示每次提交的记录

  git log --pretty=short  //以简单的形式展现，比 git log 简单些，但是实用性更好

  git log --pretty=oneline  //以单行显示每次的提交

  git log README.md  //只显示与这个文件相关的日志

  git log [folder]  //显示此目录下的日志

  git log -p  //显示文件的改动
```

## git diff

``` git
  git diff  //查看当前工作树与暂存区的差别

  git diff HEAD  //查看工作树与最新提交之间的不同
```

## git status

- 用于查看当前仓库的状态