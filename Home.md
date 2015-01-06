How to Start Out
================

(adopted shamelessly from [Soldier of Fortran](http://mainframed767.tumblr.com/post/80271459764/how-to-start-out))

* Follow this guide about hercules and getting your own mainframe running: [Running sweet Big Iron on your laptop](https://github.com/v-p-b/bigiron/blob/master/tutorial/mr_skillfull.txt)
* Read [this whole blog](http://mainframed767.tumblr.com/) from the bottom to the top. You can skim most things but there’s a lot of good information there.
* Once you’re up and running with everything working add a user using [this guide](http://patata.homeip.net/blog/add-users-to-mvs).
* Create your own logon CLIST to do something interesting
* Create your own VTAM logon screen 
* Compile netcat in OMVS (take a look at [NC110-OMVS](https://github.com/mainframed/NC110-OMVS)):  I leave it up to you to figure out how to upload it (there’s at least two ways I can think of)
* Write a JCL in ISPF to run IRRDBU01 (RACF database unload) to do some analysis of the output
* Download a copy of the RACF database and use [John the Ripper](http://openwall.com/john/) or [Hashcat](http://hashcat.net) to crack username/passwords. See how long it takes to crack hard vs easy passwords.
* Use the [DoD DISA STIG](https://web.nvd.nist.gov/view/ncp/repository/checklistDetail?id=55) for RACF and lockdown/secure your z/OS implementation: 
* Read the 12 IBM redbooks about z/OS (this one is a crazy recommendation but if you’ve got the time do this, I don’t but it’s on my list of things to check out)
* Write a simple hello world program in C and compile/execute it in TSO
