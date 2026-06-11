# Research: sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond_macvlan_ipvlan.sh

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond_macvlan_ipvlan.sh`
Purpose: verify macvlan bridge mode and ipvlan L2 mode over a bond across multiple bond modes. It reuses `bond_topo_2d1c.sh`, creates two extra namespaces, repeatedly `bond_reset`s the server bond, then exercises a full IPv4/IPv6 connectivity matrix between client, server, and xvlan endpoints; risk note: large matrix plus fixed sleeps makes it deflake-prone.
