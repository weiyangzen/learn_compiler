# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/sock_iter_batch.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/sock_iter_batch.c`
Purpose: iterator-based socket batch inspection and targeted destruction for reuseport-style scenarios. `iter_tcp_soreuse()` and `iter_udp_soreuse()` filter family/state/loopback/port, compute listener or UDP bucket values using kernel hashing fields, and stream out index plus socket cookie; `iter_tcp_destroy()` destroys a socket matching `destroy_cookie`. Dependencies are CO-RE into network internals, `test_jhash.h`, and seq-write output; risk is direct reliance on kernel hash implementation details.
