# Research: sources/bpf-next/tools/testing/selftests/net/udpgso_bench_rx.c

Source group: `group-004657-68843fe0cda8`
Grouped report: `Docs/researches/groups/group-004657-68843fe0cda8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/udpgso_bench_rx.c`
- Purpose: configurable benchmark receiver for UDP/TCP, optionally validating UDP payload patterns and GRO segment cmsg delivery.
- Important symbols/config: `parse_opts`, `do_socket`, `do_flush_udp`, `do_flush_tcp`, `recv_msg`; options govern expected packet count/len/GSO size and whether to enable `UDP_GRO`.
- Dependencies/integration: paired with `udpgso_bench_tx.c`, used by multiple shell harnesses.
- Risks/study notes: default family is IPv6 unless `-4`; UDP drain loop uses fixed `budget=256` per poll cycle; TCP verify mode is explicitly unimplemented.
