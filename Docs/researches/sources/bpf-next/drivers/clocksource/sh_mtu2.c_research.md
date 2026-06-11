# Research: sources/bpf-next/drivers/clocksource/sh_mtu2.c

Source group: `group-001197-e3ac64099124`
Grouped report: `Docs/researches/groups/group-001197-e3ac64099124_research.md`

## `sources/bpf-next/drivers/clocksource/sh_mtu2.c`
- Purpose: SuperH MTU2 periodic clockevent driver using one or more MTU2 channels, without a clocksource implementation.
- Important symbols: `struct sh_mtu2_channel`, `sh_mtu2_enable()/disable()`, `sh_mtu2_interrupt()`, `sh_mtu2_clock_event_set_periodic()`, `sh_mtu2_setup_channel()`.
- Dependencies/configuration: platform/OF driver with runtime PM and early platform support; grabs `"fck"` and per-channel IRQs by name (`"tgi%ua"`). Register access is channel-relative with a shared `TSTR`.
- Integration role: `sh_mtu2_setup()` maps the block, counts IRQs up to the three known channel offsets, requests channel IRQs, and registers each usable channel as a periodic clockevent.
- Risks: no oneshot or clocksource support; channels lacking declared interrupts are silently skipped; timer programming is fixed to divide-by-64 and TGRA periodic compare mode.
- Study notes: the event path only acknowledges `TSR_TGFA` and calls the handler. Power management is handled via runtime PM/syscore wrappers around enable/disable.
