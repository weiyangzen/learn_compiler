# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_bridge_1q.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_bridge_1q.sh`
Purpose: GRE mirror test where the underlay route resolves through a VLAN-aware bridge with PVID/VLAN membership configuration; key config is `bridge vlan add dev br1 vid 555 pvid untagged self`, host-side `h3.555`, and static neighbor priming; it depends on `mirror_gre_topo_lib.sh` and mirror helpers; integration role is to prove mirror offload survives bridge VLAN filtering in the underlay.
