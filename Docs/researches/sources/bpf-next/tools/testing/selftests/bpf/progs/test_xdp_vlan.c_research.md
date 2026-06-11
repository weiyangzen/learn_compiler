# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_vlan.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_vlan.c`
Purpose: XDP/TC selftest sample for VLAN parsing, dropping, rewriting, and header removal. Important symbols: `parse_eth_frame()` fills `struct parse_pkt`; XDP entrypoints `xdp_drop_vlan_4011`, `xdp_vlan_change`, `xdp_vlan_remove_outer`, `xdp_vlan_remove_outer2`; TC entrypoint `tc_vlan_push`. Dependencies/integration: relies on XDP metadata, `bpf_xdp_adjust_head()`, `bpf_skb_vlan_push()`, and section names (`xdp`, `tc`) to exercise attach-type behavior. Risks/study: packet bounds checks are manual; VLAN offload must be disabled or tests won’t see inline tags; `xdp_vlan_remove_outer*` depend on careful header shifting semantics and the fact that encapsulated proto overwrites `ethhdr->h_proto`.
