# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/connect6_prog.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/connect6_prog.c`
Purpose: IPv6 analog of connect rewrite/bind tests for cgroup/connect6. Important symbols are IPv6 source/destination rewrite constants and `connect_v6_prog()`/`connect_v6_deny_prog()`; it depends on `bpf_sk_lookup_{tcp,udp}()`, `bpf_bind()`, and `struct bpf_sock_tuple`, integrates as the IPv6 coverage twin of the IPv4 test, and is sensitive to exact tuple population, byte order, and stream/datagram branching.
