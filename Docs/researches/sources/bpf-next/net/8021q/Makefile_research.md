# Research: sources/bpf-next/net/8021q/Makefile

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/8021q/Makefile`
- Purpose: object composition for VLAN subsystem.
- Important symbols/config: always builds `vlan_core.o` when `VLAN_8021Q` is `y/m` via `subst m,y`, and builds module `8021q.o` from `vlan.o`, `vlan_dev.o`, `vlan_netlink.o`, optional `vlan_gvrp.o`, `vlan_mvrp.o`, `vlanproc.o`.
- Dependencies: kbuild.
- Integration role: separates core receive/offload helpers from the main VLAN module.
- Risks: none at runtime.
- Study notes: `vlan_core.o` being forced in-tree when module is `m` is a notable build detail for shared helpers.
