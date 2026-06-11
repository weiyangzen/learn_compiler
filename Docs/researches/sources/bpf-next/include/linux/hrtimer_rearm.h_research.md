# Research: sources/bpf-next/include/linux/hrtimer_rearm.h

Source group: `group-003761-805f7e474c15`
Grouped report: `Docs/researches/groups/group-003761-805f7e474c15_research.md`

## `sources/bpf-next/include/linux/hrtimer_rearm.h`
- Purpose: deferred hrtimer rearm support, primarily as thread-flag driven helpers when `CONFIG_HRTIMER_REARM_DEFERRED` is enabled.
- Important symbols: `__hrtimer_rearm_deferred()`, `hrtimer_test_and_clear_rearm_deferred_tif()`, `TIF_REARM_MASK`, `hrtimer_rearm_deferred_user_irq()`, `hrtimer_rearm_deferred_tif()`, `hrtimer_rearm_deferred()`, and `hrtimer_test_and_clear_rearm_deferred()`.
- Dependencies/integration: depends on thread flags and irq-entry/user-exit paths; designed to integrate with scheduler and syscall/user return machinery.
- Risks: correctness relies on interrupts-disabled contexts and exact flag handling. The fast paths are aggressively optimized around TIF checks, so misuse outside documented contexts would be subtle.
- Study notes: this is specialized scheduler/timekeeping glue; the key idea is postponing expensive timer reprogramming until safe exit points.
