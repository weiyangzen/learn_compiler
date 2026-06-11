# Research: sources/bpf-next/tools/testing/selftests/rseq/basic_percpu_ops_test.c

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/basic_percpu_ops_test.c`
Purpose: exercises rseq-assisted per-CPU primitives through two data structures: a per-CPU spinlock-sharded counter and a per-CPU linked list.

Important symbols/configuration: `BUILDOPT_RSEQ_PERCPU_MM_CID` switches between CPU ID and mm_cid based helpers and validation. Key primitives are `rseq_this_cpu_lock()`, `rseq_percpu_unlock()`, `this_cpu_list_push()`, and `this_cpu_list_pop()`.

Dependencies/integration: depends on `rseq.h`, thread registration/unregistration, rseq compare/store helpers, pthreads, and scheduler affinity APIs. It is a direct consumer of the `librseq.so` ABI.

Risks: `CPU_SETSIZE`-sized arrays are large but fixed; correctness assumes allowed CPUs remain stable during the test. The comment explicitly notes external affinity interference could break the final sum invariant.

Study notes: this file is valuable for understanding how rseq primitives are intended to be composed into lock-like and lockless per-CPU algorithms.
