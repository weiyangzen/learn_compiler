# Research: sources/bpf-next/tools/testing/selftests/futex/functional/futex_numa.c

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/futex/functional/futex_numa.c`
Purpose: ad hoc NUMA-aware futex2 lock/contention exerciser.

Important symbols/configuration: `struct futex_numa_32` packs lock word and node into one `u64`; `futex_numa_32_lock()` uses 64-bit CAS to update both consistently and waits via `futex2_wait`; `-N` enables `FUTEX2_NUMA`; threads verify shared counters remain consistent while optionally printing node changes.

Dependencies: `futextest.h`, `futex2test.h`, pthreads, futex2 syscalls.

Integration role: more of a stress/demo program than a strict assertion-heavy kselftest harness test.

Risks: almost no pass/fail reporting besides assertions and process exit; output is observational. Global state and lack of cleanup are acceptable for a short-lived stress tool but weak for deterministic CI.

Study notes: the lock design is useful for studying how node metadata can be carried inside the futex word pair.
