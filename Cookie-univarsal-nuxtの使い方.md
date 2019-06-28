# インストール
```
yarnの場合
---
yarn add cookie-universal-nuxt
npmの場合
---
npm install --save cookie-universal-nuxt
```
# moduleの読み込み
nuxt.config.jsにて
```
module.exports = {
...{
...
},
modules: [
  ['cookie-universal-nuxt', { parseJSON: false }]
]
}
```
# キャッシュに保存する場合(set)
setCached内にCookieとして保存したいデータを記載する。
setCachedという変数名は変更可能(const setData)でもよい
this.$cookie.set()関数の説明
第一引数は、Cookieの名前である　この場合はarticle01
第二引数は、Cookieを保存するパスと、期間を指定する。
```
export default {
  created() {
    const setCached = 
    {
      title: 'こんにちは！タイトルをキャッシュします',
      content: 'こんにちは！内容をキャッシュします。'
    }
    this.$cookies.set('article01', setCached, {
      path: '/',
      maxAge: 60 * 60 * 24 * 7
    })
  }
}
```
例えば、ログインの情報を管理したい場合は
```
export default {
    data() {
      return {
        error: null,
        id: "",
        password: "",
      }
    },
  created() {
    const setCached = 
    {
      id: this.id
      password: this.password
    }
    this.$cookies.set('article01', setCached, {
      path: '/',
      maxAge: 60 * 60 * 24 * 7
    })
  }
```
という風に記述できる

# Cookieの取得方法(get)

```
export default {
  data () {
    return {
      article01: this.$cookies.get('article01')
    }
  },
  computed: {
    article() {
      let post
      if (this.article01) {
        post = JSON.parse(this.article01)
      }
      return post
    }
  }
}
```
取得する場合のデータプロパティ
メソッド等はsetしたCookieに沿って変更する
