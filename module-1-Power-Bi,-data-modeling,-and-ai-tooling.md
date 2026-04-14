Welcome to the BIDD330_Spring_2026 wiki!

## Intro
Module 1 of this course is all about familiarizing ourselves with the tools we will be using throughout the course to complete our assignments. These include: Power BI Desktop and a cloud based Power BI workspace; SQL Server, local and On-Prem; Excel and Power Pivot; the DAX Query Language; and UW’s VPN Husky OnNet.

## Power BI Application
As part of module 1, we were tasked with building a PBI data mode and report  exploring COVID-19 data and Unemployment Data.This introductory report was published to the course Power BI workspace here: [[text](https://app.powerbi.com/links/pRMLmH9ICw?ctid=f6b6dd5b-f02f-441a-99a0-162ac5060bd2&pbi_source=linkShare&bookmarkGuid=15032730-5002-4e4f-b8ba-dd414593a6d1)](https://app.powerbi.com/links/pRMLmH9ICw?ctid=f6b6dd5b-f02f-441a-99a0-162ac5060bd2&pbi_source=linkShare&bookmarkGuid=15032730-5002-4e4f-b8ba-dd414593a6d1
)

## AI Tooling
As part of module 1, we were tasked with working with an AI tool to reverse engineer from DAX to SQL, the provided DAX code for measures for our PBI data model. I prefer Anthropic’s Claude Model, so used that for the assignment.
![alt](url)
<img width="541" height="499" alt="Screenshot 2026-04-14 174934" src="https://github.com/user-attachments/assets/0e188206-af72-4d10-8325-59e9740cee2f" />

<html><body>
<!--StartFragment--><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" id="docs-internal-guid-fae21f4f-7fff-2958-dd0a-7ab107a73bb3"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Claude generated SQL code for each of the provided measures:</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
-- DIM COUNTRY measuresSELECT COUNT(*) AS [Dim Country Total Row Count]FROM DimCountry;-- DIM DATE measuresSELECT COUNT(*) AS [Dim Date Total Row Count]FROM DimDate;-- Calculate months between start of year and end of monthSELECT     DATEDIFF(MONTH,         DATEADD(YEAR, -1, DATEFROMPARTS(YEAR(MAX([Updated])), 1, 1)),        EOMONTH(MAX([Updated]), 0)    ) + 1 AS [Dim Date Total Count Of Month]FROM FactCovid;-- DIM STATE measuresSELECT COUNT(DISTINCT [State]) AS [Dim State States Count]FROM DimStates;SELECT COUNT(*) AS [Dim State Total Row Count]FROM DimStates;-- FACT COVID measuresSELECT COUNT(*) AS [Fact Covid Total Row Count]FROM FactCovid;SELECT COUNT([Country_Region]) AS [Fact Covid Country Count]FROM FactCovid;SELECT COUNT(DISTINCT [Country_Region]) AS [Fact Covid Country Distinct Count]FROM FactCovid;SELECT COUNT(DISTINCT s.[State]) AS [Fact Covid States Distinct Count]FROM FactCovid fcINNER JOIN DimStates s ON fc.[Admin_Region_1] = s.[State];-- FACT UNEMPLOYMENT measure (rows in FactCovid that have matching state in FactUnemployment)SELECT COUNT(*) AS [Fact Unemployment Total Row Count]FROM FactCovid fcWHERE EXISTS (    SELECT 1    FROM FactUnemployment fu    WHERE fu.[State] = fc.[Admin_Region_1]);-- TOTAL DASHBOARD (sum of all row counts)SELECT     (SELECT COUNT(*) FROM DimCountry) +    (SELECT COUNT(*) FROM DimDate) +    (SELECT COUNT(*) FROM DimStates) +    (SELECT COUNT(*) FROM FactCovid) +    (SELECT COUNT(*)     FROM FactCovid fc     WHERE EXISTS (        SELECT 1        FROM FactUnemployment fu        WHERE fu.[State] = fc.[Admin_Region_1]     )    ) AS [Total Row Count of Entrie Dashboard];
--


</div><!--EndFragment-->
</body>
</html>

## Server Credentials
The data for this assignment was hosted on the On-Prem SQL Server. Connecting to this server requires utilizing the UW VPN “[huskyonnet.uw.edu](http://huskyonnet.uw.edu/)” which is accessed thru the BIG-IP EDGE Client. Once connected to the VPN, the On-Prem server can be accessed from your local copy of SQL Server. Use the provided server name, login and password credentials. A critical item however is that Encryption needs to be set to Optional, and Trust Certificate must be enforced.
<img width="507" height="533" alt="Screenshot 2026-04-14 175124" src="https://github.com/user-attachments/assets/9bccf93e-239c-41ba-999c-7d87c221160a" />

## Summary 
These tools will be used throughout the course. This introduction gave students an opportunity to familiarize themselves with the basics of the tools to prepare themselves for more challenging assignments in the future.


