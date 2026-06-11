# Research: sources/bpf-next/include/linux/spinlock_rt.h

Source group: `group-003815-81e2694e776b`
Grouped report: `Docs/researches/groups/group-003815-81e2694e776b_research.md`

## `sources/bpf-next/include/linux/spinlock_rt.h`
- Purpose / key symbols / deps: PREEMPT_RT spinlock facade, remapping `spinlock_t` operations onto `rt_mutex_base` and `rt_spin_*` functions. Provides RT-flavored init, nesting/lockdep variants, irqsave shims that set `flags = 0`, `spin_is_locked()` via `rt_mutex_base_is_locked()`, and includes `rwlock_rt.h`.
- Integration / risks / study notes: this is the reason generic `spin_lock()` can become sleepable on RT kernels. Major risk is code assuming non-sleeping semantics, real IRQ state capture, or contention reporting; `spin_is_contended()` is hardwired to 0 and irqsave macros intentionally do not preserve machine interrupt flags.
