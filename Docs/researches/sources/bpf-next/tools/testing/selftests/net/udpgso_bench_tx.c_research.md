# Research: sources/bpf-next/tools/testing/selftests/net/udpgso_bench_tx.c

Source group: `group-004657-68843fe0cda8`
Grouped report: `Docs/researches/groups/group-004657-68843fe0cda8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/udpgso_bench_tx.c`
- Purpose: high-rate sender/benchmark generator for TCP/UDP, plain sends, sendmmsg, UDP GSO, tx timestamps, and zerocopy.
- Important symbols/config: `send_tcp`, `send_udp`, `send_udp_sendmmsg`, `send_udp_segment`, errqueue handling via `flush_errqueue*`; audit counters `stat_tx_ts`, `stat_zcopies`.
- Dependencies/integration: used by all UDP GRO/GSO shell scripts; depends on `kselftest.h` for skip codes and Linux errqueue APIs.
- Risks/study notes: many option combinations are mutually constrained in `parse_opts`; audit accuracy depends on errqueue draining before timeout; throughput output mixes per-second and final aggregated reporting.
