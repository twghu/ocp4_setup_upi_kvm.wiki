Centos 8 

* Disable NetworkManager DNS in preference of dnsmasq
Following [Setting up dnsmasq on the Hypervisor](https://github.com/kxr/ocp4_setup_upi_kvm/wiki/%5BPREREQUISITE%5D-Setting-up-dnsmasq-on-the-Hypervisor) for Centos 8

The default installation has DNS on port 53. 

To use dnsmasq instead of NetworkManager for DNS

1. `/etc/NetworkManager/NetworkManager.conf` line `dns=none` is added.

```
[main]
dns=none

```
2. Restart NetworkManager

```
systemctl restart NetworkManager
```

3. `/etc/resolv.conf`

```
nameserver 127.0.0.1
search modem localdomain
nameserver 192.168.0.1
nameserver 2001:8003:7841:3000::1
```




