# Research: sources/bpf-next/tools/testing/selftests/arm64/gcs/gcs-locking.c

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/gcs/gcs-locking.c`
- Purpose: harness-based tests for shadow-stack mode locking semantics.
- Important symbols/config: `TEST(lock_all_modes)`, `valid_modes` fixture variants for mode combinations, `my_syscall2` raw two-arg syscall wrapper, tests for enable-lock-disable and lock-enable ordering.
- Dependencies: `kselftest_harness.h`, `gcs-util.h`, HWCAP_GCS, `prctl`.
- Integration role: checks one specific kernel API contract: locked mode bits must become immutable while unrelated bits remain mutable.
- Risks/study notes: assumes GCS is initially disabled and that each harness test gets a fresh forked process; this precondition is explicitly documented and important.
