# Research: sources/bpf-next/kernel/bpf/rqspinlock.c

Source group: `group-003905-bca6179c9bcd`
Grouped report: `Docs/researches/groups/group-003905-bca6179c9bcd_research.md`

## `sources/bpf-next/kernel/bpf/rqspinlock.c`

Implements a resilient queued spinlock for BPF-facing use, layering timeout/deadlock detection on top of qspinlock/MCS-style queuing and exposing it as BPF kfuncs. Core state is per-CPU `rqspinlock_held_locks` plus `struct rqspinlock_timeout`, which drive AA self-deadlock detection (`check_deadlock_AA`), limited ABBA detection across CPUs (`check_deadlock_ABBA`), and timeout enforcement (`check_timeout`, `RES_*` macros).

Important lock paths are `resilient_tas_spin_lock()` as the fallback when `CONFIG_QUEUED_SPINLOCKS` is absent, and `resilient_queued_spin_lock_slowpath()` when qspinlock support exists. The slow path reuses kernel qspinlock mechanics (`queued_fetch_set_pending_acquire`, `xchg_tail`, `grab_mcs_node`, `arch_mcs_spin_lock_contended`, `set_locked`) but adds bounded waits, queue teardown on timeout via `try_cmpxchg_tail()`, and special handling for deadlock errors versus timeout errors. The code is heavily configuration-dependent: `CONFIG_QUEUED_SPINLOCKS` gates the queueing implementation, `res_smp_cond_load_acquire` can alter timeout amortization behavior, and the implementation assumes subword atomics are available.

BPF integration is at the end of the file: `bpf_res_spin_lock`, `bpf_res_spin_unlock`, and irqsave/irqrestore variants wrap `res_spin_lock`/`res_spin_unlock`, disable preemption, manage IRQ state when needed, and report failures through `bpf_prog_report_rqspinlock_violation()` using the stream subsystem. `BTF_KFUNCS_START` registers these as kfuncs for `BPF_PROG_TYPE_UNSPEC`, so this file is both synchronization code and BPF ABI surface.

Main risks visible here are concurrency subtlety and partial deadlock coverage. ABBA detection is explicitly non-exhaustive and races against changing remote per-CPU lock tables; timeout-based recovery is the last line of defense. Queue teardown on timeout/deadlock is delicate because it manipulates shared qspinlock state while preserving lock validity. Study notes: trace the three phases separately: pending-bit optimistic spinning, MCS queue wait, and BPF wrapper/error-report path.
