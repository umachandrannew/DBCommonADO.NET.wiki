# Welcome to the DBCommonADO.NET wiki!

This is Reusable Code of Database agnostic lightweight ADO.NET leveraging the power of **System.Data.Common**.
If you don't want to use Entity Framework, this code is the simplest way for performing CRUD operations.

### What you need to do
1. Include the code file "common_ado.cs" into your project.
2. Import the Namespace "DBCommonADO.NET"
3. create Instance of class "DataConnection" with the parameter as name of the connectionstring you want to use from the config file. That's it.

**DataConnection d=new DataConnection("conn");**

## Now for the CRUD operations

### //Create--Insert
Invoke the method **** passing the "insert statement" as string

**d.DBOperation_Update("insert into tablename--blah blah..");**


### //Read
Invoke the method **DBOperation_Read** passing the "select statement" as string

**d.DBOperation_Update("select * from  tablename--blah blah..");**
The method updates the  state of DataReader **dr**

Iterate through the **d.dr** to get the result set

**while(d.dr.Read())**
**{.....}**

### //Update
Invoke the same old method **DBOperation_Update** passing the "update statement" as string

**d.DBOperation_Update("update  tablename--blah blah..");**

### //Delete
Invoke the same old method **DBOperation_Update** passing the "delete statement" as string

**d.DBOperation_Update("delete from tablename--blah blah..");**





