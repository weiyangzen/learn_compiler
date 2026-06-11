# Research: sources/bpf-next/include/linux/local_lock.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/local_lock.h`
- Purpose: public per-CPU local-lock API wrapping the implementation in `local_lock_internal.h`.
- Important symbols: `local_lock*` and `local_trylock*` acquire/release/init macros, `local_lock_is_locked`, nested-BH helpers, and generated RAII/guard helpers via `DEFINE_LOCK_GUARD_1` / `DECLARE_LOCK_GUARD_1_ATTRS`.
- Dependencies/integration: depends entirely on the internal implementation and context-analysis support; used to protect per-CPU data without exposing PREEMPT_RT differences to callers.
- Risks/study notes: semantics change materially on PREEMPT_RT (spinlock-based, still preemptible) versus !RT (preempt/IRQ disabling); callers must pick the right variant for interrupt context.
