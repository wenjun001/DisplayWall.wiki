Welcome to the DisplayWall wiki!


#! /bin/bash

while true; do
ping -w 1 -c 1 www.google.com >/dev/null
ret=$?
if [ $ret -eq 0 ]
then printf "$prefix is up"
break;
else printf "$prefix is donw \n"
fi
done
