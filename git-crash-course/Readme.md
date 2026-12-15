## Git Hidden Folder

There is a hidden folder called '.git', tells you that our project is a git repo

If we want to create a git repo in new project we create the folder and the intialize that repo using
```sh
ls -la
```

## Create New Git Project
```sh
mkdir /workspace/tmp/new-project
cd /workspace/tmp/new-project
git init
touch Readme.md
code Readme.md # maked changes to readme.md
git status
git add . 
# git add Readme.md
# git rm Readme.md
# git reset
git commit -a -m "add readme file"
```

## Cloning

We can clone three ways: HTTPS, SSH, Github CLI

```sh
mkdir /workspace/tmp
cd /workspace/tmp
```

### HTTPS

```sh
git clone https://github.com/myzo94/skills-introduction-to-codeql.git
```
## Commits
When we want to commit code we can write git commit which will open up the commit edit message in the editor of choice.

```
git commit
```
### Commit with message 
``` sh
git commit -a -m "add readme file"
```

### See the global editor
```
git config --global core.editor emacs
git config 
```
## Remote Repsitory (*Fork*)
You might fork a project to propose changes to the upstream repository. In this case, it's good practice to sync your fork with the upstream repository regularly.

```sh
git remote -v
```
> fetch 
> push
> If require, pleaes add remote repository 

```sh
git remote add https://github.com/ORIGINAL-OWNER/Spoon-Knife.git
```

## Branches

## List Branches
```sh
git branch
```

### New Branch Create
```sh
git branch dev
```

### Checkout the branch
```sh
git checkout dev
```

### Create new branch and checkout
```sh
git checkout -b dev
```

### Delete branch 
```sh
git branch -D dev
```

### Rename the branch name
```sh
git branch -m dev dev-rename
```
> dev: old branch name
> dev-rename: *New Branch Name*

## Remotes

## Stashing

## Merging

## Add

### Add all files
```
git add .
```

### Add single files
``` 
git add Readme.md
```

## Reset
Reset allows you to staged changes to be unstaged. This is useful when you revert all files not to be commited

``` sh
git add .
git reset
```
> git reset will revert a git add.

## Status
Git status shows you what files will or will not be commited.
```
git status
```

## Log
```
git log
git log --oneline
git log --graph --oneline
```

## Push
When we want to push a repo to our remote origin
```
git push
```

## Remove Project
```sh
rm -rf "project-name"
```

## Link
http://github.com/codespaces