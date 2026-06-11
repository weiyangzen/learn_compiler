# Research: sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond-lladdr-target.sh

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond-lladdr-target.sh`
Regression for using an IPv6 link-local target in `ns_ip6_target`/ARP validation mode. It builds switch/host namespaces, waits for the bridge link-local address to pass DAD, configures a mode-1 bond with `arp_validate 3 arp_interval 1000`, and checks the bond reaches `LOWER_UP`; timing sensitivity around DAD and namespace setup is the main risk.
