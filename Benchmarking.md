**Dispatch patterns**

#DispatchedFutureHandler Test

Two DispatchedFutureHandler strategies were compared:
* BlockingRspCorrelator - waits for the response of the first request before dispatching the second request;
* MsgIdRspCorrelator - dispatches all the requests and upon response matches their Request-ID -> Response-Correlation-ID;

##Burst Test

During the test 1000 messages were dispatched. The Endpoint Proxy client code was not using blocking methods, instead it waited for all responses to arrive;

###BlockingRspCorrelator BURST 1000 messages / log level: error
------------------------------------------------------------------------
Average Time (6 consecutive executions): 5.4266s
Median Time  (6 consecutive executions): 5.4885s

Final Memory: 10M/212M
------------------------------------------------------------------------

###MsgIdRspCorrelator BURST 1000 messages / log level: error
------------------------------------------------------------------------
Average Time (6 consecutive executions): 4.1361s
Median Time  (6 consecutive executions): 4.1160s

Final Memory: 8M/150M
------------------------------------------------------------------------

##Sequential test

During the test 10 messages are dispacthed. However the client code will wait for the response of each message, before dispatching the second one.

###BlockingRspCorrelator SEQUENTIAL 100 messages / log level: error
------------------------------------------------------------------------
Average Time (6 consecutive executions): 11.02s
Median Time  (6 consecutive executions): 11.0025s

Final Memory: 10M/212M
------------------------------------------------------------------------

###MsgIdRspCorrelator SEQUENTIAL 100 messages / log level: error
------------------------------------------------------------------------
Average Time (6 consecutive executions): 14.9233s
Median Time  (6 consecutive executions): 14.8595s

Final Memory: 10M/212M
------------------------------------------------------------------------

*Test Context*
* Test platform: CPU: Intel(R) Core(TM) i7-5500U CPU @ 2.40GHz
* executed on 1.0.0-snapshot at May 01 16:18:30 2016