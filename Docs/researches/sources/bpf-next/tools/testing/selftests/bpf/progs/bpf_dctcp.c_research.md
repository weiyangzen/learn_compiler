# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_dctcp.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_dctcp.c`
BPF DCTCP struct_ops implementation with fallback congestion-control switching, `sk_stg_map` usage, alpha tracking in `struct bpf_dctcp`, CE-state ACK handling, and two exported `tcp_congestion_ops` (`dctcp_nouse`, `dctcp`). Integration role is ECN-aware CC testing plus socket-option recursion/EBUSY cases; study focus is how init path intentionally exercises repeated `TCP_CONGESTION` changes.
