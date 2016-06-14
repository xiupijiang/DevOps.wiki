1.启动vi

1）vi filename

2）如果文件存在，则打开并显示内容

3文件不存在，在第一次保存时创建新文件

2.vi的三种模式

1）命令模式，可以移动光标，修改、删除、复制、搜索

2）插入模式，通过aio进入，可以修改文件内容

3）拓展模式，通过：进入，退出、保存、查找替换

3.移动光标

1）h,j,k,l->左下上右，或者使用方向键

2）W下一个字符，b上一个字符

3）（上一个句子，）下一个句子，（上一个段落，）下一个段落

4.命令模式下修改、复制、删除等操作

Line Change:cc Delete:dd Yank:yy

Letter Change:cl Delete:dl Yank:yl

word Change:cw Delete:dw Yank:yw
