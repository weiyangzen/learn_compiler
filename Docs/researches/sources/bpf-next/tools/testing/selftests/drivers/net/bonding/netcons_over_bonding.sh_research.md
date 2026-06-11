# Research: sources/bpf-next/tools/testing/selftests/drivers/net/bonding/netcons_over_bonding.sh

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/bonding/netcons_over_bonding.sh`
Purpose: stress coexistence rules between bonding and netconsole/netpoll using four `netdevsim` ports across TX/RX namespaces. Important flows are bond creation/linking, dynamic netconsole target setup, positive test of netpoll on the bond device, negative tests on enslaved/IFF_DISABLE_NETPOLL devices, and transitions where bond membership changes while netconsole is enabled. Risk/study note: this mutates live modules, configfs, `/proc/sys/kernel/printk`, and `/tmp`, and uses shared shell helpers from `lib_netcons.sh` for most cleanup.
