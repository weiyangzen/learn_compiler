# Research: sources/bpf-next/tools/testing/selftests/net/so_txtime.c

Source group: `group-004653-273ea32d8979`
Grouped report: `Docs/researches/groups/group-004653-273ea32d8979_research.md`

## `sources/bpf-next/tools/testing/selftests/net/so_txtime.c`
- Purpose: end-to-end sender/receiver test tool for `SO_TXTIME`, including delivery-time scheduling, receive-side timing validation, and transmit error-queue handling.
- Important symbols/configuration: global config tracks clock (`CLOCK_TAI` or `CLOCK_MONOTONIC`), port, allowed variance, optional mark, and start time; `timed_send` encodes `{payload, delay_us}` items parsed from CLI; `setsockopt_txtime()` verifies `SO_TXTIME` round-trips; TX mode sends one-byte datagrams with optional `SCM_TXTIME`, RX mode measures arrival times against `glob_tstart`, and error-queue readers decode `SO_EE_ORIGIN_TXTIME` plus `SO_EE_CODE_TXTIME_*`.
- Dependencies/integration: uses Linux timestamping/error queue APIs, UDP sockets, and is orchestrated by `so_txtime.sh` with namespace-local qdisc configuration.
- Risks/study notes: timing thresholds are intentionally tight and environment-sensitive; `parse_io()` converts delays from milliseconds-like CLI units into microseconds then nanoseconds, so preserving unit conventions matters; behavior differs depending on qdisc support (`fq` vs `etf`).
