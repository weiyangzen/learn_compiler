# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_topo_lib.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_topo_lib.sh`
Purpose: generic three-host mirror topology library used by both GRE and VLAN mirror tests; important symbols are `mirror_topo_{h1,h2,h3,switch}_{create,destroy}` and the bridge `br1` with `tc qdisc add dev $swp1 clsact`; it depends on `lib.sh` for simple interface/VRF helpers; integration role is a minimal reusable L2 domain with one capture host off the switch.
