# 格式
以< key >开始，以< /key >结束
如< color=yellow >艾利克< /color >

# 静态样式

## 字体
font=fontname

通过GTxt.add_font(fontname, filename)设置
如< font=msyh >艾利克< /color >

## 字体大小
size=20

## 字体颜色
color=colorname

color val的格式是rgba

默认配色
![richtext-color](richtext-color.png "Preview")

配色可以通过GTxt.add_color(name, val)来扩展

## 文字描边

用< edge >...< /edge > 开启描边

用< edge size=2.2 >...< /edge > 设置描边宽度，默认是1

用< edge color=#00ff22ff >...< /edge > 设置描边颜色，默认是黑色

可以组合使用< edge size=2.2 color=#00ff22ff >...< /edge >

## 图像资源

可以引入游戏中用到的任何素材（包括动画、粒子等）来图文混排

< file >123< /file >
123是随意的字符，个数控制资源显示的数量

编辑器中的格式 < file path=D:/test.png >1< /file >

游戏中的格式 < file pkg=ui export=zz >1< /file > 其中pkg是包名，export是export name

# 动态样式

< dynamic=? start=? max=? min=? glyph_dt=? time_dt=? >...< /dynamic >

start是初始值

max和min控制这个值的范围

glyph_dt是字符之间的变化量，也就是后一个字符与前一个字符之间的插值

time_dt是时间变化量，是每一帧的变化量

* alpha：用来做淡入淡出
< dynamic=alpha start=0 max=1 min=0 glyph_dt=-0.05 time_dt=0.05 >...< /dynamic >

* scale：用来做放大缩小
< dynamic=scale start=0.1 max=1 min=0 glyph_dt=-0.05 time_dt=0.05 >...< /dynamic >

* offset_x：水平方向的偏移
< dynamic=offset_x start=100 max=1000 min=0 glyph_dt=50 time_dt=-30 >...< /dynamic >

* offset_y：竖直方向的偏移
< dynamic=offset_y start=100 max=1000 min=0 glyph_dt=50 time_dt=-30 >...< /dynamic >

效果可以混合使用

## 例子

![dynamic-style](richtext_dynamic.gif "dynamic")

"123< dynamic=offset_x start=100 max=1000 min=0 glyph_dt=50 time_dt=-30 >4123412341234< /dynamic >1234< dynamic=alpha start=0 max=1 min=0 glyph_dt=-0.05 time_dt=0.05 >123412341234123< /dynamic >412341234123< dynamic=scale start=0.1 max=1 min=0 glyph_dt=-0.05 time_dt=0.05 >412341234123412341234123412341234< /dynamic >12341234< dynamic=offset_y start=100 max=1000 min=0 glyph_dt=50 time_dt=-30 >1234123412341234123412341234123412341234< /dynamic >"

# 装饰

![richtext-decoration](richtext-decoration.png "decoration")

< decoration=type >...< /decoration >

type可以填的值：

* overline 上划线

* underline 下划线

* strikethrough 删除线

* border 边框

* bg 背景

可以组合color字段，如< decoration=overline color=red >1234< /decoration >
color参考[here](https://tea.ejoy.com/LR/gtxt/wiki/Richtext#%e5%ad%97%e4%bd%93%e9%a2%9c%e8%89%b2)
