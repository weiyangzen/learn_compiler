# Research: sources/bpf-next/kernel/kcsan/selftest.c

Source group: `group-003917-7801e779d009`
Grouped report: `Docs/researches/groups/group-003917-7801e779d009_research.md`

## `sources/bpf-next/kernel/kcsan/selftest.c`
- Purpose: short boot-time selftests for watchpoint encoding, matching logic, and a reduced barrier-instrumentation sanity check.
- Important symbols/configuration: `test_encode_decode()`, `test_matching_access()`, `test_barrier()`, and the `RUN_TEST` harness in `kcsan_selftest()`.
- Dependencies: random helpers, KCSAN runtime state on current task, `encoding.h`, spinlocks/atomics for barrier checks.
- Integration role: early validation that basic watchpoint math and key barrier instrumentation are sane before the full runtime is relied on.
- Risks: much narrower than the KUnit suite; it validates core invariants but not the full reporting/runtime interaction surface.
- Study notes: `test_matching_access()` documents an intentional design choice: zero-sized accesses are filtered earlier rather than making `matching_access()` more expensive.
