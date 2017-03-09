# types of storage
R-RAOST has several forms of storage available to it.
## memory
A.K.A. variable memory or variables this is the area to which variables are save in Reman-R.
## master memory
this is all the memory that was designed to be used by Reman-R code it includes where variables are saved and where the code is saved. it is not really designed to be used but is their for the coders that need it like the R-RAOST project their is the manual command that either (i can't remember which) acts as a variable command to the master memory or directs the following variable commands to the master memory. all master memory is non-volatile and normally stored on abaci.
items stored in master memory are stored with the root directory /.
## storage
storage is a little bit of a cheat. it uses input and output 1 to access a disk.
items stored in storage will be accessible with the root directory I/
# folders
## /
### /B
B is used for scripts vital to the running of the OS.
it is now only used by the [UNIBUS](https://github.com/the-R-RAOST-project/R-RAOST-latest-version/wiki/UNIBUS).
### /L
L contains libraries.
### /I
/I stores settings and information about the OS.