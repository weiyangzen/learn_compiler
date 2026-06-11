# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_sk_assign.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sk_assign.c`
TC program that parses Ethernet/IP/TCP/UDP tuples, looks up or sources a socket from `server_map`, and assigns it with `bpf_sk_assign()`. Important symbols are the iproute2/libbpf dual map definitions, `get_tuple()`, `handle_udp()`, `handle_tcp()`, and the distinction between `bpf_sk_lookup_udp()` vs `bpf_skc_lookup_tcp()`. It integrates as packet-to-socket steering coverage; risk centers on exact tuple bounds checks and pointer-type differences between TCP and UDP lookup helpers.
