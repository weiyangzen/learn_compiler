# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_bridge_1d.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_bridge_1d.sh`
Purpose: verifies GRE mirroring when the underlay next hop resolves through a VLAN-unaware bridge; important config is the added `br2`, direct host routes via `br2`, and permanent neighbor entries in the tests; it depends on the standard mirror GRE topology plus `mirror_*` helpers; risk/study note: success depends on bridge L2 forwarding for the remote endpoint rather than a plain L3 device, so neighbor priming is made explicit.
