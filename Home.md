@[TOC]
# **彩易通业务文档**

## 1.** **产品介绍**

“彩e通”是一款以用户对彩票进行二次交易的彩票交易平台为定义的手机端App，用户可以通过这款App下单自己想投注的比赛，在比赛结束的前5分钟停止二次交易，为广大彩民提供便捷的投注体验。

## **2.** **产品分析**

### **2.1** **用户需求分析**

彩民在买到体育彩票后只有两种结果，中和不中，中途想出售也没有平台，彩e通便是一个为广大彩民提供二次交易的平台。

## **3.** **产品结构**
![img](https://github.com/wang-pan0724/caiyiImg/blob/master/wps2.jpg)

## **4.** **用户操作主流程**

![img](https://github.com/wang-pan0724/caiyiImg/blob/master/wps3.jpg) 

在首页选择竞彩足球/竞彩篮球页面，在选完比赛进行下一步时，如果用户没有登录，则直接跳转到登录页面

## **5.** **页面详细功能说明**

### **5.1** **首页**

无论用户是否已经登录App，在有网络的状态下，首页是可以访问的

![img](https://github.com/wang-pan0724/caiyiImg/blob/master/wps4.png) 

### **5.2登录/注册**

用户在没有登录时访问“交易”或“我的”，会直接跳进登录页面登录，如果用户还没有账号，则可以填写手机号、登录密码、短信验证码、彩店邀请码进行注册。

![img](https://github.com/wang-pan0724/caiyiImg/blob/master/wps5.jpg)![img](https://github.com/wang-pan0724/caiyiImg/blob/master/wps6.jpg) 

### **5.3竞彩足球页面**

有五种过关方式：胜平负、混合过关、比分、总进球、半全场

一场比赛只能选择一种玩法进行串关。

所有比赛的玩法，都有可能出现单关

胜平负/让球胜平负页面

![img](https://github.com/wang-pan0724/caiyiImg/blob/master/wps7.jpg) 

混合过关/比分

![img](https://github.com/wang-pan0724/caiyiImg/blob/master/wps8.jpg)![img](https://github.com/wang-pan0724/caiyiImg/blob/master/wps9.jpg) 

 

总进球/半全场

![img](https://github.com/wang-pan0724/caiyiImg/blob/master/wps10.jpg)![img](https://github.com/wang-pan0724/caiyiImg/blob/master/wps11.jpg) 

点击下一步

![img](https://github.com/wang-pan0724/caiyiImg/blob/master/wps12.jpg) 

##### 0：过关方式

如果竞彩比赛都是单关，过关方式有单关选项，如果竞彩比赛中有非单关的选项，过关方式没有单关选项（只要有任意一场比赛中一个选项为“非单关”则整个订单便不能进行单关投注）；

选择n（1<n<9）场比赛进入确认订单页的过关方式默认为n串1

##### 1：删除比赛

单场比赛的单关投注不支持删除比赛，提示“至少选择一场比赛”

大于两场的比赛均可以删除，等于两场的比赛，如果删除非单关比赛，提示“至少选择两场比赛”，否则可以删除；

##### 2：做胆

单关玩法不支持做胆，过关方式必须为串关才可以做胆，且所选赛事场次n需满足2<n<9，同时过关方式m串一m必须满足2≤m＜8；

必须在确定过关方式的状态下才能选择是否做胆。

增加或改变过关方式已选的全部做胆比赛恢复为未做胆状态。

当选择的做胆数量已达最大时，其余比赛的胆按钮将灰化，点击时提示“当前过关方式已达最大设胆数量”

![img](https://github.com/wang-pan0724/caiyiImg/blob/master/wps13.jpg) 

##### 3：投注倍数

默认投注倍数为1倍，点击“+”可以增加倍数，增加频率为1，最大值为10000.点击“-”可以减小倍数，每次减小1，最小值为1.

##### 4：注数

所选的可投注选项总和

*（单关）注数=比赛A投注选项数量+比赛B投注选项数量+……+比赛x投注选项数量

*（最大串关）注数=比赛A投注选项数量✖比赛B投注选项数量✖……比赛x投注选项数量

*非最大串关（不做胆）

所选场次n（1<n<9）,串关方式为m串一(1<m≤n) 共有![img](https://github.com/wang-pan0724/caiyiImg/blob/master/wps14.png)个组合。

注数= -组合![img](https://github.com/wang-pan0724/caiyiImg/blob/master/wps15.png)（比赛A投注选项数量✖比赛B投注选项数量✖……比赛x投注选项数量）+ 组合![img](https://github.com/wang-pan0724/caiyiImg/blob/master/wps16.png)（比赛A投注选项数量✖比赛B投注选项数量✖……比赛x投注选项数量 ）+ ……+组合![img](https://github.com/wang-pan0724/caiyiImg/blob/master/wps17.png) （比赛A投注选项数量✖比赛B投注选项数量✖……比赛x投注选项数量）  

*****非最大串关（含胆）

胆：作为彩民最为看好的选项，在非最大串关中的每一项组合中必须有作为胆的的这场比赛。所选场次n（1<n<9）,串关方式为m串一(1<m＜n) 做胆数量为x（x必须符合比赛场次和串关之间的最大胆数关系）共有 ![img](https://github.com/wang-pan0724/caiyiImg/blob/master/wps18.png)个组合。

注数=组合![img](https://github.com/wang-pan0724/caiyiImg/blob/master/wps19.png)（胆1比赛投注选项数量✖胆2比赛投注选项数量✖……胆x比赛选项数量✖比赛A投注选项数量✖比赛B投注选项数量✖……比赛z投注选项数量）+…组合![img](https://github.com/wang-pan0724/caiyiImg/blob/master/wps20.png)（胆1比赛投注选项数量✖胆2比赛投注选项数量✖……胆x比赛选项数量✖比赛A投注选项数量✖比赛B投注选项数量✖……比赛z投注选项数量）

 

##### 5：投注金额

投注金额=注数✖2✖倍数

##### 6：预计奖金

投注选项最小sp✖2✖倍数~投注选项最大sp✖2✖倍数

 

 

 

 

 