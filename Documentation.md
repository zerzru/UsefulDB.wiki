# Documentation

Welcome to the UsefulDB documentation! This document can change, sometimes visit this page.
Coming soon i'wll made beautiful version of documentation on site scgofficial.esy.es/UsefulDB/

## Class create

This class contain 3 subclass and 1 function:
-class user
-class table
-class database
-function info()

### :/ subclass user

This subclass contain 2 functions:
-function info()
-function params()

Function params() contain 3 args: <br>
-name <br>
-password <br>
-confirm <br>

In code, this function look like this: <br>

![code-example-creating-user](https://raw.githubusercontent.com/ZerZru/UsefulDB/master/images/code-creating-user-example.PNG)

"Confirm" argument need for confirm your choise. If you have a super-user, you can use do anything with framework.
Argument name will give name your super-user. Is it will be "Admin"? "AK-47"? "PewDiePie"?
Argument password - super-user password. Need for auth in command panel.

### :/ subclass database

This subclass contain 2 functions: <br>
-info()
-params()

Function params() contain 1 argument:
-name

In argument "name" you give name for your database.

### :/ subclass table

This subclass contain 2 functions:
-info()
-params()

Function params() contain 2 arguments:
-name
-columns

Argument "name" will give name for table, "columns" will give count of columns in table: you need 1 column? 2? 3? more? Framework made this special for you.

## Class delete

This class contain 3 class and 1 function:
-class user
-class table
-class database
-function info

### :/ subclass 