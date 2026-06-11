# Research: sources/bpf-next/tools/testing/selftests/net/lib/xdp_native.bpf.c

Source group: `group-004647-ad24ca4d81b8`
Grouped report: `Docs/researches/groups/group-004647-ad24ca4d81b8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/lib/xdp_native.bpf.c`
Feature-rich XDP BPF test program driven by `map_xdp_setup`: supports pass, drop, TX echo, tail adjustment, and head adjustment modes, while recording per-action counters in `map_xdp_stats`. Core routines are `filter_udphdr()` for packet selection, `xdp_mode_*` handlers, and the head/tail adjust paths that rewrite IP/UDP lengths and checksums while using helpers like `bpf_xdp_pull_data`, `bpf_xdp_adjust_*`, `bpf_xdp_store_bytes`, and `bpf_csum_diff`. Dependencies are advanced XDP helper availability, UDP-only parsing, and map-configured parameters such as target port, adjustment offset, and tag byte; integration is a programmable kernel-side target for XDP functional tests. Risks: checksum/length updates are subtle, helper availability is partly weak-linked, and offset bounds are manually constrained with custom logic that is easy to misread. Study note: this file is a compact catalog of verifier-friendly packet mutation patterns.
