# syscons
Add the following lines to the end of default in `/etc/login.conf`.
```
:charset=ISO-8859-15:\
:lang=sv_SE.ISO8859-15:
```

Run `cap_mkdb /etc/login.conf`.

Add the following lines to `/etc/rc.conf`.
```
font8x8="iso15-8x8"
font8x14="iso15-8x14"
font8x16="iso15-8x16"
```

Reboot.

# vt
Add `kern.vty="vt"` to `/boot/loader.conf`

Add the following lines to the end of default in `/etc/login.conf`.
```
:charset=UTF-8:\
:lang=en_US.UTF-8:
```

Run `cap_mkdb /etc/login.conf`.

Reboot.