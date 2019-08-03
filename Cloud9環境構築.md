## 概要
- 環境構築手順

Cloud9　環境作成
名前入れる
設定はデフォルト
a few minutes　待つ

welcomeページから
Create Lambda Function
Fuction name　：check
Application name :Alexa-app

select runtime Node.js 8.10
empty-node.js
next

Function Trigger : none
Next

デフォルトのまま
Next

Finish

```
vocstartsoft:~/environment $ cd Alexa-app/

vocstartsoft:~/environment/Alexa-app $ git init
Initialized empty Git repository in /home/ec2-user/environment/Alexa-app/.git/

vocstartsoft:~/environment/Alexa-app (develop) $ git config --global user.name "（ユーザ名）"
vocstartsoft:~/environment/Alexa-app (develop) $ git config --global user.email "（メールアドレス）"

//削除
rm .gitignore　

vocstartsoft:~/environment/Alexa-app (master) $ git remote add origin https://github.com/systemcreation2019/ALEXA_VACANCY_CHECK_SKILL.git

vocstartsoft:~/environment/Alexa-app (master) $ git fetch -a
remote: Enumerating objects: 16, done.
remote: Counting objects: 100% (16/16), done.
remote: Compressing objects: 100% (12/12), done.
remote: Total 16 (delta 2), reused 10 (delta 1), pack-reused 0
Unpacking objects: 100% (16/16), done.
From https://github.com/systemcreation2019/ALEXA_VACANCY_CHECK_SKILL
 * [new branch]      develop    -> origin/develop
 * [new branch]      master     -> origin/master


vocstartsoft:~/environment/Alexa-app (master) $ git pull --rebase origin master
From https://github.com/systemcreation2019/ALEXA_VACANCY_CHECK_SKILL
 * branch            master     -> FETCH_HEAD

vocstartsoft:~/environment/Alexa-app (master) $ git branch -a
* master
  remotes/origin/develop
  remotes/origin/master
vocstartsoft:~/environment/Alexa-app (master) $ git checkout develop
Branch develop set up to track remote branch develop from origin.
Switched to a new branch 'develop'
vocstartsoft:~/environment/Alexa-app (develop) $ git branch -a
* develop
  master
  remotes/origin/develop
  remotes/origin/master

//check ディレクトリ削除
rm -rf ./check
デプロイ
Lambdaでhandlerを書き換え
```