# Research: sources/bpf-next/include/linux/timer.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/timer.h`
- Purpose: core low-resolution timer API, initialization macros, flags, and lifecycle functions.
- Important symbols: timer flags `TIMER_DEFERRABLE`, `TIMER_PINNED`, `TIMER_IRQSAFE`; initializers `DEFINE_TIMER`, `timer_setup()`, `timer_setup_on_stack()`; query `timer_pending()`; queue/control APIs `add_timer*`, `mod_timer*`, `timer_delete*`, `timer_shutdown*`; jiffies rounding helpers.
- Dependencies: `ktime`, debugobjects, lockdep, `timer_types.h`, hrtimer linkage for `it_real_fn`.
- Integration role: standard infrastructure for deferred callbacks scheduled by jiffies-based expiration on per-CPU timer wheels.
- Risks/study notes: comments explicitly warn that `TIMER_IRQSAFE` is special-case infrastructure, not a general execution model; initialization must respect on-stack debugobject rules; delete vs shutdown semantics are separate and worth following in implementation.
