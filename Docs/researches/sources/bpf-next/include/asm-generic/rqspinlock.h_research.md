# Research: sources/bpf-next/include/asm-generic/rqspinlock.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/rqspinlock.h`
- Purpose: resilient spinlock API with timeout/deadlock-detection support, optionally layered on queued spinlocks.
- Key symbols/config: `struct rqspinlock`, BPF-visible `struct bpf_res_spin_lock`, per-CPU `rqspinlock_held_locks`, helpers `grab_held_lock_entry`, `release_held_lock_entry`, `res_spin_lock/unlock`, `raw_res_spin_lock*`; behavior differs with `CONFIG_QUEUED_SPINLOCKS`.
- Dependencies/integration: depends on atomics, per-CPU ops, preemption/IRQ control, time constants, and optional qspinlock slowpath.
- Risks/study notes: comments document NMI/reentrancy and ABBA/AA detection subtleties; held-lock stack ordering is intentionally simple and forbids out-of-order unlocks.
