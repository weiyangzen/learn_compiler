# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/xdp_hw_metadata.c

Source group: `group-004602-c6323a0418c9`
Grouped report: `Docs/researches/groups/group-004602-c6323a0418c9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/xdp_hw_metadata.c`
- Purpose: XDP frags program that harvests hardware metadata hints and forwards selected UDP traffic to AF_XDP while tracking skip/fail/redirect counts.
- Key symbols: `xsk` map, global counters `pkts_skip/pkts_fail/pkts_redir`, ksym metadata helpers for timestamp/hash/VLAN, and per-packet `struct xdp_meta` population.
- Dependencies/integration: requires `xdp_metadata.h`, `bpf_xdp_adjust_meta`, optional VLAN parsing, and `bpf_redirect_map`.
- Risks/study notes: metadata is only populated for UDP dport 9091; helper errors are stored into metadata fields rather than causing drop, which makes the program useful for feature discovery.
