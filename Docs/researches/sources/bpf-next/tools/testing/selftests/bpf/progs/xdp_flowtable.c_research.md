# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/xdp_flowtable.c

Source group: `group-004602-c6323a0418c9`
Grouped report: `Docs/researches/groups/group-004602-c6323a0418c9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/xdp_flowtable.c`
- Purpose: XDP flowtable lookup smoke test for IPv4/IPv6 TCP/UDP flows using a local ksym prototype for `bpf_xdp_flow_lookup`.
- Key symbols: local mirror structs `bpf_flowtable_opts___local`, `flow_ports___local`; helpers `xdp_flowtable_offload_check_iphdr` and `_check_tcp_state`; `stats` map incremented on successful lookup.
- Dependencies/integration: `xdp.frags` section, `bpf_fib_lookup` tuple filling, IPv4 fragment/IP-options exclusion, IPv6 hop-limit check, and ksym flow lookup.
- Risks/study notes: intentionally incomplete local type declarations mean this file is tightly tied to kernel BTF layout expectations; good reference for prefilter conditions before offload lookup.
