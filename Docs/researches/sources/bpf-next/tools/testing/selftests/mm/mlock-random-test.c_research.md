# Research: sources/bpf-next/tools/testing/selftests/mm/mlock-random-test.c

Source group: `group-004635-be85ef8dd4af`
Grouped report: `Docs/researches/groups/group-004635-be85ef8dd4af_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/mlock-random-test.c`
- Purpose/integration: randomized stress test for `mlock()` and `mlock2(MLOCK_ONFAULT)` under and above `RLIMIT_MEMLOCK`, with post-checks against `/proc/self/status` and `/proc/self/smaps`.
- Key points: `set_cap_limits()` clamps memlock rlimits and drops `CAP_IPC_LOCK`, `test_mlock_within_limit()` expects success on random subranges of a small chunk, and `test_mlock_outof_limit()` expects repeated failure without increasing `VmLck`; dependencies are libcap, `mlock2.h`, and procfs parsing; risks/study notes: randomness is time-seeded per test, so failures are not very reproducible, and the local `mlock2_()` helper correctness directly affects observed errno behavior.
