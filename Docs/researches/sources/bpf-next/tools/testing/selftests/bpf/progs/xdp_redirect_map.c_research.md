# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/xdp_redirect_map.c

Source group: `group-004602-c6323a0418c9`
Grouped report: `Docs/researches/groups/group-004602-c6323a0418c9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/xdp_redirect_map.c`
- Purpose: basic XDP redirect/count/MAC-capture test programs used by redirect selftests.
- Key symbols: `tx_port` devmap; fixed redirect entry programs `xdp_redirect_map_{0,1,2}`; packet counter map `rxcnt`; MAC capture map `rx_mac`; helpers `xdp_count` and `store_mac`.
- Dependencies/integration: direct Ethernet parsing, `bpf_redirect_map`, `bpf_map_lookup_elem`, `bpf_map_update_elem`, and `bpf_printk`.
- Risks/study notes: counts/stores only IPv4 packets to reduce test noise; useful as simple fixtures rather than verifier regressions.
