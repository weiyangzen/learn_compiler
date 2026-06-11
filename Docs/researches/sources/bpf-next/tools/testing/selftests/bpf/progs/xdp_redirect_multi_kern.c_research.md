# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/xdp_redirect_multi_kern.c

Source group: `group-004602-c6323a0418c9`
Grouped report: `Docs/researches/groups/group-004602-c6323a0418c9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/xdp_redirect_multi_kern.c`
- Purpose: multi-destination XDP redirect test using both `DEVMAP` and `DEVMAP_HASH`, including chained `xdp/devmap` execution and per-protocol redirect flags.
- Key symbols: `map_all`, `map_egress`, `mac_map`, `redirect_flags`; main program `xdp_redirect_map_multi_prog`; chained programs `xdp_redirect_map_all_prog` and `xdp_devmap_prog`.
- Dependencies/integration: reads L2 protocol, optionally consults redirect flags map, redirects via `bpf_redirect_map`, and on devmap egress rewrites source MAC from `mac_map`.
- Risks/study notes: protocol dispatch defaults matter: IPv4 broadcasts excluding ingress, IPv6 redirects to ingress ifindex, others broadcast; `h_proto` handling is central to test expectations.
