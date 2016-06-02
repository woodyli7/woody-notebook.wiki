##CSS 排版重要概念
- Margin重叠

![Margin Overlap](http://7xuxx1.com1.z0.glb.clouddn.com/16-6-2/12676515.jpg)

- Float
> 當元素被設定浮動時，會自動變成區塊顯示元素 (display: block) ，這時候我們就可以設定元素的 width 和 height 了。不過要注意一點：當我們把 position 設為 absolute 時，浮動會失效。

- CSS — Reset Style-sheet to `border-box`

```*{ -moz-box-sizing:border-box; box-sizing:border-box; }```

```
*, *:after, *:before { 
  -webkit-box-sizing: border-box;
  /*unnecessary in new webkit browsers */
  -moz-box-sizing: border-box;
  /*unnecessary in new Firefox browsers */
 box-sizing: border-box;
```

##BootStrap Grid##
```
<div class="row">
  <div class="col-md-4">.col-md-4</div>
  <div class="col-md-4">.col-md-4</div>
  <div class="col-md-4">.col-md-4</div>
</div>

<div class="row">
  <div class="col-md-6">.col-md-6</div>
  <div class="col-md-6">.col-md-6</div>
</div>
```
[Bootstrap Documentation](http://getbootstrap.com/css/#grid)


##引用Google字体和连接CSS
```
<!doctype html>
<html>
  <head>
    <link rel="stylesheet" href="https://s3.amazonaws.com/codecademy-content/courses/ltp/css/bootstrap.css">
    <link href='https://fonts.googleapis.com/css?family=Libre+Baskerville:400,700,400italic' rel='stylesheet' type='text/css'>
    <link rel="stylesheet" href="style.css">
  </head>
```
```
html, body {
  margin: 0;
  padding: 0;
  font-family: 'Libre Baskerville', sans-serif;
}
```

##容易忘记的语法
```
div:nth-child(2n+1)   
border-radius: 5px
```

Background Image
```
background: url(bg.png) no-repeat top center;
background-size: cover;/auto 100%;
height: 500px;
```

##难点
####Inline, Inline-Block & Block

> inline：不接受width&height  
> block&inline-block： 接受width&height  

####Float vs Inline-block vs Bootstrap Grid
float:left&right 

Clear:left/right/both`footer`

####Relative vs Absolute
相对于前一个元素的位置 vs 相对于母元素的位置
>Absolutely positioned elements are moved in relation to their closest relatively positioned parent element. Should a relatively positioned parent element not exist, the absolutely positioned element will be positioned in relation to the <body> element.

##参考阅读
[**CSS Positioning**](http://learn.shayhowe.com/html-css/positioning-content/)