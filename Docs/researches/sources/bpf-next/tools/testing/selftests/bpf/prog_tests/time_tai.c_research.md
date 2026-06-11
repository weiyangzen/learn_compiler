# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/time_tai.c

Source group: `group-004589-eaeae8768df5`
Grouped report: `Docs/researches/groups/group-004589-eaeae8768df5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/time_tai.c`
- Purpose: verifies a BPF program can obtain TAI time correctly and that the returned timestamps are non-zero, monotonic, not in the future, and within a 1-second tolerance of user-space `CLOCK_TAI`.
- Important symbols: `ts_to_ns()`, `TAI_THRESHOLD`, `test_time_tai()`. The test recovers two timestamps from `skb.tstamp` and `skb.cb[0..1]`.
- Dependencies: `test_time_tai.skel.h`, `bpf_prog_test_run_opts`, `pkt_v4` from `network_helpers.h`, and `clock_gettime(CLOCK_TAI)`.
- Integration role: a focused verifier/selftest for time helper behavior via synthetic packet execution.
- Risks: timing window is intentionally loose but still host-clock dependent; failures could come from environment time behavior rather than pure logic.
- Study notes: this is a good example of using `bpf_prog_test_run_opts` with a synthetic `__sk_buff` context and validating results through modified context fields.
