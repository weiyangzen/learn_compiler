# Research: sources/bpf-next/kernel/locking/spinlock.c

Source group: `group-003921-8e3a10701592`
Grouped report: `Docs/researches/groups/group-003921-8e3a10701592_research.md`

## `sources/bpf-next/kernel/locking/spinlock.c`
- Purpose: exported SMP/debug spinlock and rwlock API bodies, plus optional preemption-friendly lock-acquire loops under `CONFIG_GENERIC_LOCKBREAK`.
- Important symbols/config: `BUILD_LOCK_OPS()` emits `__raw_spin/read/write_lock*` variants when generic lockbreak is enabled; numerous `_raw_spin_*` and `_raw_read/_raw_write_*` exported wrappers are conditionally emitted based on `CONFIG_INLINE_*` and `CONFIG_PREEMPT_RT`; `in_lock_functions()` identifies the `__lockfunc` text range.
- Dependencies: relies on arch raw lock primitives, preemption/IRQ helpers, lockdep, and optional MMIO writeback per-CPU state.
- Integration role: this is the glue layer between inlined/raw arch lock operations and exported kernel symbols used across the tree.
- Risks: behavior changes significantly with config: preemptible spinning only exists in one config slice; PREEMPT_RT omits rwlock raw APIs here because they are substituted elsewhere.
- Study notes: most logic is build-time plumbing. The interesting part is `BUILD_LOCK_OPS()`, which shows how “lockbreak” temporarily re-enables preemption while spinning.
