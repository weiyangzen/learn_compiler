# Research: sources/bpf-next/lib/tests/test_ratelimit.c

Source group: `group-003987-0417c2c8ad09`
Grouped report: `Docs/researches/groups/group-003987-0417c2c8ad09_research.md`

## `sources/bpf-next/lib/tests/test_ratelimit.c`
Purpose: regression tests for `___ratelimit()` in both simple timing and multithreaded stress scenarios. The smoke test checks interval/burst semantics; the stress test checks accounting consistency under contention.

Important symbols/config: `DEFINE_RATELIMIT_STATE(testrl, TESTRL_INTERVAL, 3)`, `stressrl = RATELIMIT_STATE_INIT_FLAGS(..., RATELIMIT_MSG_ON_RELEASE)`, and worker struct `stress_kthread`. Stress duration and thread count are driven by `HZ` and `cpu_online_mask`.

Dependencies/integration: depends on ratelimit core, KUnit, scheduler timeouts, kernel threads, and CPU topology. The stress child calls `ratelimit_state_reset_miss()` to fold missed counts back into observable test results.

Risks/study notes: this suite is slow and timing-sensitive by design; it is marked with `KUNIT_CASE_SLOW`. Global mutable state (`doneflag`, static ratelimit state) means isolation assumptions matter if reused or reordered.
