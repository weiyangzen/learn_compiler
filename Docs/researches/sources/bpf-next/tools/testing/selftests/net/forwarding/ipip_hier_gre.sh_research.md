# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/ipip_hier_gre.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/ipip_hier_gre.sh`
Purpose: hierarchical-topology IPv4 GRE test without keys; key symbols are `sw*_hierarchical_create gre ...` and `gre_hier4()`; it depends on `ipip_lib.sh` for VRF-separated underlay/overlay construction and on `lib.sh` for harness behavior; in practice it is a thin selector for one topology mode.
