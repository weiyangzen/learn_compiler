# Research: sources/bpf-next/kernel/sched/membarrier.c

Source group: `group-003934-f373168ff8fe`
Grouped report: `Docs/researches/groups/group-003934-f373168ff8fe_research.md`

## `sources/bpf-next/kernel/sched/membarrier.c`
Purpose: implementation of `membarrier(2)` syscall and its expedited registration/execution paths, including sync-core and rseq variants.

Important symbols/configuration:
- Command masks: `MEMBARRIER_CMD_BITMASK`, optional sync-core and rseq bitmask fragments.
- IPI helpers: `ipi_mb()`, `ipi_sync_core()`, `ipi_rseq()`, `ipi_sync_rq_state()`.
- Registration/update paths: `membarrier_exec_mmap()`, `membarrier_update_current_mm()`, `membarrier_register_*()`, `sync_runqueues_membarrier_state()`.
- Execution paths: `membarrier_global_expedited()`, `membarrier_private_expedited()`.
- Syscall entry: `SYSCALL_DEFINE3(membarrier, ...)`.

Dependencies:
- Uses `current->mm`, `mm->membarrier_state`, per-rq `membarrier_state`, RCU iteration over `rq->curr`, and cross-CPU calls (`smp_call_function_*`, `on_each_cpu_mask`).
- Config-dependent features: `CONFIG_ARCH_HAS_MEMBARRIER_SYNC_CORE`, `CONFIG_RSEQ`.
- Serialized by `membarrier_ipi_mutex`.

Integration role:
- Exposes userspace-visible memory ordering guarantees by coordinating scheduler state, mm registration state, and remote CPU barriers.
- Scheduler must keep `rq->membarrier_state` synchronized with `mm->membarrier_state` for fast eligibility checks.

Risks:
- Correctness depends on barrier placement; the large header comment documents exact ordering scenarios.
- Registration readiness is split into “bit set” and “READY” states; callers may get `-EPERM` if not registered.
- CPU-targeted RSEQ expedited command has stricter flag semantics (`MEMBARRIER_CMD_FLAG_CPU` only there).

Study notes:
- The two key concepts are registration propagation to runqueues and expedited execution over CPUs currently running the target mm.
- Pay attention to optimizations that skip the current CPU except for sync-core, and why.
