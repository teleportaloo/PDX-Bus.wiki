PDX Bus has a URL scheme that can be used to launch the app and do different things.  Here is the documentation on how to use it:

# Arrivals for a single stop

pdxbus://\<stop id\>
* <stop id> is a number
* e.g. pdxbus://365

# Open a named bookmark
pdxbus://bookmark=\<exact bookmark name\>
* e.g. pdxbus://bookmark=Downtown to home

# Open a bookmark by number
pdxbus://bookmarknumer=\<number\>
* e.g. pdxbus://bookmarknumber=1
* Counting starting at 1 from the list of bookmarks

# Open trip planner
pdxbus://tripplanner

# Open to automatic commuter bookmark
pdxbus://commuter

# Open to QR code reader
pdxbus://qrcode

# Find nearby stops
pdxbus://nearby

# Find nearly stops (advanced!)
pdxbus://nearby&show=\<show\>&distance=\<distance\>&mode=\<mode\> 

* \<show\> can be 'maps', 'routes' or 'arrivals'
* \<distance\> can be 'closest', '0.5', '1', or '3'
* \<mode\> can be 'bus', 'train' or 'both'.

