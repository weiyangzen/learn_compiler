# Research: sources/bpf-next/tools/testing/selftests/bpf/test_tcpnotify.h

Source group: `group-004604-fe46319b0964`
Grouped report: `Docs/researches/groups/group-004604-fe46319b0964_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/test_tcpnotify.h`
- Purpose: shared layout/constants for TCP notify tests.
- Important symbols/config:
  - `struct tcpnotify_globals` with `total_retrans` and `ncalls`.
  - `struct tcp_notifier` event payload with four byte-sized fields.
  - `TESTPORT` fixed at `12877`.
- Dependencies: none beyond include guards.
- Integration role: userspace/BPF ABI for perf-event payload validation and global counters.
- Risks:
  - Fixed port constant can collide in hostile environments.
  - Include guard name `_TEST_TCPBPF_H` is misleading/reused naming, though still functional locally.
- Study notes: event validation in userspace depends on exact byte values in `struct tcp_notifier`.
