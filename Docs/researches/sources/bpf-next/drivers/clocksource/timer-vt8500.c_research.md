# Research: sources/bpf-next/drivers/clocksource/timer-vt8500.c

Source group: `group-001199-9c5811301b9e`
Grouped report: `Docs/researches/groups/group-001199-9c5811301b9e_research.md`

## `sources/bpf-next/drivers/clocksource/timer-vt8500.c`
- Purpose: VT8500 timer driver exposing a 3 MHz 32-bit clocksource and a one-shot clockevent from a shared timer block.
- Important symbols: global `regbase`, static `clocksource`, and static `clockevent`; `vt8500_timer_read()` and `vt8500_timer_set_next_event()` poll access-status bits before touching counter/match registers.
- Configuration details: minimum event delta is `16` ticks, max registered event is `0xf0000000`; timer setup clears status, sets match to `~0`, and binds the clockevent to CPU0.
- Dependencies: OF MMIO/IRQ helpers, generic clocksource/clockevent APIs, `request_irq()`.
- Integration role: early-init driver via `TIMER_OF_DECLARE(vt8500, "via,vt8500-timer", ...)`.
- Risks: hardware access is timeout-polled with loop counts derived from `loops_per_jiffy`, so extremely slow or wedged hardware can still yield stale reads/writes; only one-shot mode is supported.
- Study notes: the driver treats the clocksource as authoritative when programming the next alarm, then rejects events that are already within `MIN_OSCR_DELTA` of expiry.
