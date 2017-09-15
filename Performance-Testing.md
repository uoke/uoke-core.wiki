## 實際運行中的流程圖

![](http://blog.acghx.net/wp-content/uploads/2017/09/callgraph-768x692.png)




## 實際運行中的測試性能報告
> 基于 大Json数据测试 ( 文本测试2次 )

> ab -c 1000 -n 20000 http://www.mytag.hk/Test/Index





root@m:~# ab -n 2000 -c 80 http://www.mytag.hk/Test/Index
This is ApacheBench, Version 2.3 <$Revision: 1604373 $>
Copyright 1996 Adam Twiss, Zeus Technology Ltd, http://www.zeustech.net/
Licensed to The Apache Software Foundation, http://www.apache.org/

Benchmarking www.mytag.hk (be patient)
Completed 200 requests
Completed 400 requests
Completed 600 requests
Completed 800 requests
Completed 1000 requests
Completed 1200 requests
Completed 1400 requests
Completed 1600 requests
Completed 1800 requests
Completed 2000 requests
Finished 2000 requests
Server Software: nginx
Server Hostname: www.mytag.hk
Server Port: 80

Document Path: /Test/Index
Document Length: 12385 bytes

Concurrency Level: 80
Time taken for tests: 5.611 seconds
Complete requests: 2000
Failed requests: 190
(Connect: 0, Receive: 0, Length: 190, Exceptions: 0)
Non-2xx responses: 25
Total transferred: 22886775 bytes
HTML transferred: 22421000 bytes
Requests per second: 356.43 [#/sec] (mean)
Time per request: 224.447 [ms] (mean)
Time per request: 2.806 [ms] (mean, across all concurrent requests)
Transfer rate: 3983.19 [Kbytes/sec] received

Connection Times (ms)
min mean[+/-sd] median max
Connect: 0 23 29.4 6 158
Processing: 5 199 90.3 195 509
Waiting: 1 180 85.1 170 493
Total: 19 222 86.2 217 510

Percentage of the requests served within a certain time (ms)
50% 217
66% 257
75% 274
80% 290
90% 337
95% 378
98% 408
99% 435
100% 510 (longest request)

 
root@m:~# ab -n 2000 -c 80 http://www.mytag.hk/Test/Index
This is ApacheBench, Version 2.3 <$Revision: 1604373 $>
Copyright 1996 Adam Twiss, Zeus Technology Ltd, http://www.zeustech.net/
Licensed to The Apache Software Foundation, http://www.apache.org/

Benchmarking www.mytag.hk (be patient)
Completed 200 requests
Completed 400 requests
Completed 600 requests
Completed 800 requests
Completed 1000 requests
Completed 1200 requests
Completed 1400 requests
Completed 1600 requests
Completed 1800 requests
Completed 2000 requests
Finished 2000 requests
Server Software: nginx
Server Hostname: www.mytag.hk
Server Port: 80

Document Path: /Test/Index
Document Length: 0 bytes

Concurrency Level: 80
Time taken for tests: 4.874 seconds
Complete requests: 2000
Failed requests: 1814
(Connect: 0, Receive: 0, Length: 1814, Exceptions: 0)
Non-2xx responses: 22
Total transferred: 22663614 bytes
HTML transferred: 22197572 bytes
Requests per second: 410.32 [#/sec] (mean)
Time per request: 194.970 [ms] (mean)
Time per request: 2.437 [ms] (mean, across all concurrent requests)
Transfer rate: 4540.67 [Kbytes/sec] received

Connection Times (ms)
min mean[+/-sd] median max
Connect: 0 20 26.7 7 140
Processing: 6 171 69.3 172 391
Waiting: 3 152 66.0 148 370
Total: 6 191 65.8 185 399

Percentage of the requests served within a certain time (ms)
50% 185
66% 213
75% 233
80% 245
90% 273
95% 307
98% 348
99% 379
100% 399 (longest request)