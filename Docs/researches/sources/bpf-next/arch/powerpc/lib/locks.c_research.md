# Research: sources/bpf-next/arch/powerpc/lib/locks.c

Source group: `group-000833-3d6c4ed4d6a9`
Grouped report: `Docs/researches/groups/group-000833-3d6c4ed4d6a9_research.md`

## `sources/bpf-next/arch/powerpc/lib/locks.c`
Shared-processor LPAR spin/yield helpers that let waiters donate time to a preempted lock holder. `splpar_spin_yield()` and `splpar_rw_yield()` inspect the embedded holder CPU, fetch its yield count, and call `yield_to_preempted()` only if the lock state is unchanged after an `rmb()`. Integration is with `CONFIG_PPC_SPLPAR` and scheduler/hypervisor support; the main correctness point is the recheck after reading `yield_count`.
