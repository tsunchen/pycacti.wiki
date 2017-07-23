Welcome to the pycacti wiki!

[2017-07-23]:
1. 增加实时def模块，附件显示预期的实时图表，为跟进做好准备[code: 2017-07-23]

[2017-07-21]:
Auto Cacti Report 
实验目的：
引入多线程的cacti报告采集生成，目的提高和充分利用CPU的性能！


[2017-07-20]:
Auto Cacti Report 
1. 自动化输出cacti报告的图表，获取cacti数据生成图表manji.png；
    设计目的省略步骤如下：
    A. url输入，
    B. 用户登录界面， 
    C. search项目输入，
    D. 截取时间段和日期的刷新，
2. 本次升级的目标是自动发送邮件的考虑
    定时发送邮件；
设计流程如下：
1. python pycacti-manjisweet.py
2. mutt -s "manjisweet attachment-png" chen.chaoqun@21viacloud.com < test.txt -a /backups/localroot/pub/easybridge-BA/manjisweet/1500336000.0.png
如果发现no command , 补充安装：(yum install mutt)


[2017-07-16]
效果：附件中人工截图与自动截图一致
1. 自动化输出cacti报告的图表
    设计目的省略步骤如下：
    A. url输入，
    B. 用户登录界面， 
    C. search项目输入，
    D. 截取时间段和日期的刷新，
2. 下次升级的目标是自动发送邮件的考虑


[2017-07-15]: 
自动化cacti的参数准备：
110.173.1.249/graph.php?action=zoom&local_graph_id=9172&rra_id=0&graph_start=1500022847&graph_end=1500109247
110.173.1.249/graph.php?action=zoom&local_graph_id=9172&rra_id=0&graph_start=1500022800&graph_end=1500109200
110.173.1.249/graph.php?action=zoom&local_graph_id=9172&rra_id=0&graph_start=1499961600&graph_end=1500048000

