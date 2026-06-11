# Research: sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond-arp-interval-causes-panic.sh

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond-arp-interval-causes-panic.sh`
Purpose: regression reproducer for a historical bonding panic when switching from mode 1 to mode 0 with `arp_interval`/`arp_ip_target`. It builds client/server namespaces with a veth pair, proves connectivity in each configuration, and sets `/proc/sys/kernel/panic` to force reboot if the kernel oopses; risk note: it changes a global panic timeout and does not restore it.
