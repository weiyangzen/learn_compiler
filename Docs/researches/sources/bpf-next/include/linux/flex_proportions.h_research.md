# Research: sources/bpf-next/include/linux/flex_proportions.h

Source group: `group-003757-5b5527aec2bd`
Grouped report: `Docs/researches/groups/group-003757-5b5527aec2bd_research.md`

## `sources/bpf-next/include/linux/flex_proportions.h`
- Purpose: floating/flexible proportion accounting with global aging periods and per-CPU local event counters.
- Important symbols:
  - Precision constants `FPROP_FRAC_SHIFT`, `FPROP_FRAC_BASE`.
  - Global state `struct fprop_global` with `percpu_counter`, `period`, `seqcount_t`.
  - Local state `struct fprop_local_percpu` with its own counter, last-seen period, and raw spinlock.
  - APIs for init/destroy, period advancement, accumulation, max-fraction-limited accumulation, and fraction computation.
  - `fprop_inc_percpu()` wraps add with IRQ save/restore.
- Dependencies: percpu counters, spinlocks, seqlocks, GFP flags.
- Integration role: shared rate-limiting/fair-share primitive for subsystems that need decaying proportions without global hot locks.
- Risks: lock/IRQ discipline matters; local state tracks periods separately, so missed transitions or calling conventions around `__fprop_add_percpu*` are easy to get wrong.
- Study notes: this header exposes algorithm shape but not policy; understanding `periods` aging semantics requires the implementation.
