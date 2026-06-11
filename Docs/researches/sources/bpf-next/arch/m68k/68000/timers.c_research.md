# Research: sources/bpf-next/arch/m68k/68000/timers.c

Source group: `group-000753-96d83a49e49c`
Grouped report: `Docs/researches/groups/group-000753-96d83a49e49c_research.md`

## `sources/bpf-next/arch/m68k/68000/timers.c`
- Purpose: generic hardware timer and low-resolution clocksource support for m68328-family non-MMU systems.
- Important symbols/config: compile-time timer source selection via `CLOCK_SOURCE`, `CLOCK_PRE`, and `TICKS_PER_JIFFY`; `hw_tick()` services Timer1 IRQ; `m68328_clk` is a 32-bit continuous clocksource; `m68328_hwclk()` exposes a minimal RTC read path.
- Dependencies: uses DragonBall VZ timer/RTC registers from `<asm/MC68VZ328.h>`, generic IRQ and clocksource APIs, and `mach_sched_init` hookup from `m68328.c`.
- Integration role: `hw_timer_init()` requests `TMR_IRQ_NUM`, programs compare/prescaler, enables Timer1, and registers the clocksource. This is the scheduler tick source for supported boards.
- Risks/study notes: `hw_tick()` resets `TSTAT` with `TSTAT &= 0`, which is unusual and only correct if the register is write-clear-like. Error handling logs failed `request_irq()` but still programs the timer. RTC support only fills hour/min/sec and hardcodes date fields.
