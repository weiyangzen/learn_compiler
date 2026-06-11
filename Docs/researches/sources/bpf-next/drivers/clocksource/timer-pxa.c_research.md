# Research: sources/bpf-next/drivers/clocksource/timer-pxa.c

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-pxa.c`
Implements the PXA OS timer, using OSCR as clocksource/sched_clock and OSMR0 as a oneshot clockevent. Important symbols are the OST register macros, `pxa_osmr0_set_next_event()` with `MIN_OSCR_DELTA`, suspend/resume save/restore state under `CONFIG_PM`, and `pxa_timer_common_init()`; dependencies include OF clock/MMIO/IRQ, `clocksource/pxa.h`, and optional non-DT `pxa_timer_nodt_init()`. Integration role: DT init maps the shared watchdog/timer block and registers a single oneshot event device plus the clocksource. Risks/study notes: minimum-delta correctness is explicit, PM resume adjusts `OSMR0` rather than `OSCR` to preserve monotonicity, and legacy non-DT entry still exists.
