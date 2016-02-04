-- Revenue by Platform

Select
"Platform",
sum ("Revenue") as " Revenue"
from
(
Select 
case when "doorstepId" in ('android','androidHd','ipad','iphone','ipod')  then 'Mobile'
     when "doorstepId" in ('web','myvudu')  then 'Web'  
     when "doorstepId" in ('xboxOne','xbox')  then 'Xbox'   
     Else 'LUA' End as "Platform",
sum("revenue") as "Revenue"
from reportspg."purchasesInfo" 
where "purchaseTime" between '2015-07-01' and '2015-12-31'
group by 
"doorstepId"
) A 
group by "Platform"