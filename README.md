# fms2atc - Convert X-PLANE flightplans to 124thATC #

124thATC is a great ATC plugin for X-Plane 11. Importing a flightplan from the aircraft's FMC doesn't work with 737-800 ZiboMod and 
Toliss A3XX, because these aircrafts have their own FMC implementation. So I was looking for a convenient way to get the flightplan 
into the ATC Dialog without the need to enter all the waypoints. This little commandline tool reads the flightplan from FMS file, extracts 
the waypoints and writes them to the file "LASTFLIGHTPLAN.txt". If 124ATC is loaded then, this flightplan is shown in the ATC dialog and can 
easily be filed to ATC.