下面给你一份**可直接复制使用、从 0 推到 GitHub 的完整 Markdown 指令汇总**（含全局 GitLab、本项目 GitHub 的配置）。

```markdown
# Git 新建项目并推送到 GitHub（全局 GitLab、单项目 GitHub）

## 一、事前准备（网页操作）
1. GitHub 右上角 `+` → **New repository**
2. 仓库名：随意（如 `demo-project`）
3. **不要勾选**：README、.gitignore、License
4. 点 **Create repository**
5. 复制 HTTPS 地址：
```
   https://github.com/你的用户名/仓库名.git
   ```

---

## 二、本地初始化与配置（终端执行）

### 1. 进入你的项目文件夹
```bash
cd /path/to/你的文件夹
   ```

### 2. 初始化 Git（本地变成 Git 仓库）
```bash
git init
```

### 3. **仅当前项目配置 GitHub 身份（不影响全局 GitLab）**
```bash
git config --local user.name "你的GitHub用户名"
git config --local user.email "你的GitHub邮箱"
```

### 4. **仅当前项目配置代理（如你之前的 6789）**
```bash
git config --local http.proxy http://127.0.0.1:6789
git config --local https.proxy http://127.0.0.1:6789
```

### 5. 查看当前项目配置（确认）
```bash
git config --local --list
```

---

## 三、添加文件 & 提交

### 1. 添加所有文件到暂存区
```bash
git add .
```

### 2. 提交到本地仓库
```bash
git commit -m "feat: 初始化项目"
```

---

## 四、关联远程 GitHub

### 1. 添加远程仓库（origin）
```bash
git remote add origin https://github.com/你的用户名/仓库名.git
```

### 2. 查看远程是否正确
```bash
git remote -v
```

---

## 五、分支处理（master → main 统一）

### 推荐：本地分支改为 main（与 GitHub 默认一致）
```bash
git branch -M main
```

---

## 六、推送到 GitHub

### 首次推送（建立关联）
```bash
git push -u origin main
```

### 后续推送（只需）
```bash
git push
```

---

## 七、认证说明（HTTPS）
- 用户名：GitHub 用户名
- 密码：**使用 GitHub PAT（个人访问令牌）**，不是登录密码  
  生成位置：GitHub → Settings → Developer settings → Personal access tokens

---

## 八、常见错误与解决

### 1. error: src refspec main does not match any
- 原因：没提交就 push
- 解决：
  ```bash
  git add .
  git commit -m "init"
  ```

### 2. 分支名不一致（本地 master，远程 main）
```bash
git branch -M main
git push -u origin main
```

### 3. 远程已存在（fatal: remote origin already exists）
```bash
git remote remove origin
git remote add origin https://github.com/你的用户名/仓库名.git
```

---

## 九、全局与局部配置隔离（你要的模式）
- **全局默认 GitLab**
  ```bash
  git config --global user.name "GitLab用户名"
  git config --global user.email "GitLab邮箱"
  git config --global http.proxy "GitLab代理或空"
  ```
- **单个项目用 GitHub（--local）**
  上面第 3、4 步已做到，互不影响。
```

如果你愿意，我可以把这份内容再精简成一份**“新手一键复制版”**（只留必敲命令）。