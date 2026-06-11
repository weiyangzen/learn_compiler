# Research: sources/bpf-next/drivers/clocksource/timer-ti-dm.c

Source group: `group-001199-9c5811301b9e`
Grouped report: `Docs/researches/groups/group-001199-9c5811301b9e_research.md`

## `sources/bpf-next/drivers/clocksource/timer-ti-dm.c`
- Purpose: full OMAP/TI dual-mode timer platform driver exposing a reusable COMEDI-like timer API to other kernel drivers, with runtime PM, context save/restore, timer allocation, and clock parent control.
- Important symbols: `struct dmtimer` tracks MMIO layout, errata, PM state, reservation, and notifiers; `dmtimer_read()`/`dmtimer_write()` abstract posted vs non-posted access; `_omap_dm_timer_request()` allocates timers by id/capability/node/any from a global list.
- Key configuration/errata: OMAP3+/AM33xx use `OMAP_TIMER_ERRATA_I103_I767`, disabling posted mode when counter reads are possible; `omap_timer_match[]` supplies platform data for errata and ops; OMAP1 uses a legacy pdata callback for clock source switching.
- Dependencies: platform bus, runtime PM, CPU cluster PM notifiers, common clock framework, DT match data, and register definitions from `clocksource/timer-ti-dm.h`.
- Integration role: generic low-level service layer for PWM/remoteproc/other TI drivers plus the early system-timer code in `timer-ti-dm-systimer.c`; probe adds each timer to a global registry used by request/free helpers.
- Risks: start/stop semantics rely on balanced runtime-PM ownership; allocation/reservation is list-based and stateful, so misuse of request/free APIs can strand timers; behavior differs substantially between legacy non-DT and DT paths.
- Study notes: follow `omap_dm_timer_probe()` first, then `omap_dm_timer_prepare()`, then the exported ops table `dmtimer_ops`; the file splits “core timer service” from “system timer selection” cleanly.
