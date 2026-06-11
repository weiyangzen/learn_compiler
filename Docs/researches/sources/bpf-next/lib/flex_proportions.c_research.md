# Research: sources/bpf-next/lib/flex_proportions.c

Source group: `group-003969-4b80db46995d`
Grouped report: `Docs/researches/groups/group-003969-4b80db46995d_research.md`

## `sources/bpf-next/lib/flex_proportions.c`
- Purpose: tracks exponentially decayed proportions of event classes over time, with global and per-CPU state.
- Important symbols/config: `fprop_global_init()/destroy()`, `fprop_new_period()`, `fprop_local_init_percpu()/destroy_percpu()`, `fprop_reflect_period_percpu()`, `__fprop_add_percpu()`, `fprop_fraction_percpu()`, `__fprop_add_percpu_max()`, and `PROP_BATCH`.
- Dependencies/integration: built on `percpu_counter`, `seqcount`, IRQ disabling around global period updates, and raw spinlocks for per-CPU local state aging.
- Risks/study notes: callers must ensure period transitions are not concurrent, lazy per-class aging means reads can trigger state updates, and counters are clamped so fractions remain sensible even with percpu counter error; the global event counter starts at `1` to avoid zero-denominator special cases.
