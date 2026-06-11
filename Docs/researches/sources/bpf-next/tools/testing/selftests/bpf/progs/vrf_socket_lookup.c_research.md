# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/vrf_socket_lookup.c

Source group: `group-004602-c6323a0418c9`
Grouped report: `Docs/researches/groups/group-004602-c6323a0418c9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/vrf_socket_lookup.c`
- Purpose: functional TC/XDP program for socket lookup on IPv4 traffic, with globals steering whether TC or XDP path runs and whether TCP uses `sk` vs `skc` lookup.
- Key symbols: global controls `lookup_status`, `test_xdp`, `tcp_skc`; shared `socket_lookup()` parses Ethernet/IP and calls `bpf_sk_lookup_tcp`, `bpf_skc_lookup_tcp`, or `bpf_sk_lookup_udp`.
- Dependencies/integration: packet parsing via `iphdr`/`ethhdr`, namespace flag `BPF_F_CURRENT_NETNS`, and reference release via `bpf_sk_release`.
- Risks/study notes: parser is intentionally minimal and only supports non-fragmented IPv4 L4 tuple extraction from `iph->saddr`; output is side-effected through globals rather than maps.
