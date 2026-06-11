# Research: sources/bpf-next/tools/testing/selftests/proc/proc-uptime.h

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/proc/proc-uptime.h`
- Purpose: shared helpers for proc uptime tests.
- Important symbols: `clock_boottime()` returns centiseconds from `CLOCK_BOOTTIME`; `proc_uptime(int fd)` parses the first uptime field from `/proc/uptime` using `pread()` and `xstrtoull()` from `proc.h`.
- Dependencies/integration: includes `proc.h`; assumes fixed `seconds.centiseconds` formatting and only consumes two fractional digits.
- Risks/study notes: parser is intentionally strict and assert-heavy; any formatting drift in `/proc/uptime` trips the test.
