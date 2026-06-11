# Research: sources/bpf-next/include/linux/spinlock_api_smp.h

Source group: `group-003815-81e2694e776b`
Grouped report: `Docs/researches/groups/group-003815-81e2694e776b_research.md`

## `sources/bpf-next/include/linux/spinlock_api_smp.h`
- Purpose / key symbols / deps: SMP/debug raw spinlock API declarations plus inline implementations around `do_raw_spin_*`. Exposes `_raw_spin_lock*`, `_raw_spin_unlock*`, `assert_raw_spin_locked()`, `in_lock_functions()`, trylock helpers, and optional macro substitution to arch inlined forms via `CONFIG_INLINE_SPIN_*`. Depends on preemption, local IRQ/BH control, lockdep (`spin_acquire`/`spin_release`), and `LOCK_CONTENDED`.
- Integration / risks / study notes: comment states out-of-line pieces live in `kernel/spinlock.c`; these wrappers combine lockdep accounting with preempt/irq state transitions. Main risks are sequencing bugs if callers mismatch irqsave/irqrestore or assume trylock leaves preemption state untouched; PREEMPT_RT rwlocks are explicitly excluded here.
