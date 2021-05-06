## amaotoは、zinbei zinbeijettの派生です。 

## jruby -S gem install amaoto

```markdown
amadare   [zinbeiの派生]

> amadare 
Amaoto version, author + Lisence.
> amadare -v
How to use, engine version up status.

amaoto    [zinbeijettの派生]  
> engine (zinbeijett: * 1.0.2.2)

raindrop  [zinbeiwの派生]
> 機能限定版
```

## raindrop function.

Japanese message.

```markdown
unbre       JRubyでハローワールド

fibonacci   指定した数字のフィボナッチ数列を表示します

fizz        指定した数字のFizzBizz解答を表示します

week        曜日の判定プログラムです

rss         指定したRSSの投稿時間帯を判別します

reader      RSSの取得先からタイトル表示

result      rssの記号を個数としてカウントします
```

English message.

```
unbre       Hello world at JRuby

fibonacci   Displays the Fibonacci sequence of the specified numbers

fizz        Displays the FizzBizz answer of the specified number

week        It is the judgment program of the day of the week

rss         Determine RSS posting time zone

reader      TiTle from where to get RSS

result      Counts the symbol of rss as the number
```

## jruby -S amaoto

#### .zshrc or .bashrc any message add.

```zsh
alias amaoto="jruby -S amaoto"
alias amadare="jruby -S amadare"
alias raindrop="jruby -S raindrop"
```

### word search (Akisui project)

```markdown
cd amaoto

> java -jar Akisui.jar
```