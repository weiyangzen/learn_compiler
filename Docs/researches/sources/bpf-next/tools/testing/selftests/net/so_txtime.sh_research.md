# Research: sources/bpf-next/tools/testing/selftests/net/so_txtime.sh

Source group: `group-004653-273ea32d8979`
Grouped report: `Docs/researches/groups/group-004653-273ea32d8979_research.md`

## `sources/bpf-next/tools/testing/selftests/net/so_txtime.sh`
- Purpose: regression harness for `SO_TXTIME` over veth-connected namespaces for IPv4 and IPv6, with both `fq` and optional `etf` qdiscs.
- Important symbols/configuration: provisions `NS1`/`NS2`, fixed MAC/IP pairs, schedules synchronized TX/RX runs using a future nanosecond start time from `date`, and wraps expected-pass vs expected-fail cases in `do_test`/`do_fail_test`.
- Dependencies/integration: requires `ip`, `tc`, `date`, `mktemp`, network namespaces, and the `so_txtime` binary; `tc qdisc replace ... etf` is treated as a feature probe.
- Risks/study notes: highly timing-sensitive and explicitly tolerates slow machines via `KSFT_MACHINE_SLOW`; correctness depends on both kernel scheduling and qdisc semantics.
