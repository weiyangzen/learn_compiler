# Research: sources/bpf-next/net/8021q/vlan_mvrp.c

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/8021q/vlan_mvrp.c`
- Purpose: VLAN-specific binding of generic MRP to MVRP.
- Important symbols: multicast address `MRP_MVRP_ADDRESS`, `vlan_mrp_app`, wrappers mirroring GVRP.
- Dependencies: `<net/mrp.h>`, VLAN private data.
- Integration role: advertises VLAN membership using EtherType-based MVRP on the real device.
- Risks: same 802.1Q-only restriction as GVRP; correctness depends on generic MRP vector-attribute engine.
- Study notes: `pkttype.type = htons(ETH_P_MVRP)` and `version = 0` define the on-wire application identity.
