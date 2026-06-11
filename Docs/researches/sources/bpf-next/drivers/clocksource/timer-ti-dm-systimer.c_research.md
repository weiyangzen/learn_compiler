# Research: sources/bpf-next/drivers/clocksource/timer-ti-dm-systimer.c

Source group: `group-001199-9c5811301b9e`
Grouped report: `Docs/researches/groups/group-001199-9c5811301b9e_research.md`

## `sources/bpf-next/drivers/clocksource/timer-ti-dm-systimer.c`
- Purpose: early-boot system-timer selector for TI DMTimers, choosing which DT timer instance becomes clocksource, clockevent, or per-CPU fallback timer.
- Important symbols: global `counter_32k`, `clocksource`, and `clockevent` cache one-time selection; `dmtimer_systimer_select_best()` combines 32 KHz counter detection, always-on timer discovery, and first-available fallback; `dmtimer_systimer_setup()` maps/register-configures a timer instance.
- Configuration rules: preferred timers must be DT-marked with `ti,no-reset-on-init` and `ti,no-idle`; non-secure timers also require `assigned-clocks` and `assigned-clock-parents`; DSP/PWM timers are excluded.
- Dependencies: OF matching and address translation, timer register layout constants from `clocksource/timer-ti-dm.h`, `of_clk_set_defaults()`, `cpuhp_setup_state()`, and `TIMER_OF_DECLARE()` hooks for many TI compatibles.
- Integration role: turns raw DMTimer IP blocks into the kernel’s system clockevent/clocksource before the generic `timer-ti-dm` platform driver claims them; also carries DRA7 per-CPU timer quirk handling.
- Risks: several quirks are keyed by exact machine compatibles and physical addresses, so DT mistakes can silently change timer selection; cleanup is intentionally minimal because this is boot-time infrastructure, not a removable driver.
- Study notes: clocksource vs clockevent selection is policy-heavy: if a usable 32 KHz counter exists, DMTimer usually only supplies clockevent; `am43` and certain OMAP3 boards force DMTimer clocksource paths.
