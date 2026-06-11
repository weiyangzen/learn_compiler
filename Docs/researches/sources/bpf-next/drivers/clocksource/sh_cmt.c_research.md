# Research: sources/bpf-next/drivers/clocksource/sh_cmt.c

Source group: `group-001197-e3ac64099124`
Grouped report: `Docs/researches/groups/group-001197-e3ac64099124_research.md`

## `sources/bpf-next/drivers/clocksource/sh_cmt.c`
- Purpose: large multi-flavor SuperH/R-Car CMT driver supporting 16/32/48-bit hardware variants, with channels usable as clockevents, clocksources, or both.
- Important symbols: `struct sh_cmt_info`, `struct sh_cmt_channel`, `sh_cmt_enable()/disable()`, `sh_cmt_clock_event_program_verify()`, `sh_cmt_interrupt()`, `sh_cmt_register_clocksource()`, `sh_cmt_register_clockevent()`, `sh_cmt_setup_channel()`.
- Dependencies/configuration: platform or OF data selects a `sh_cmt_info` model describing register width, accessors, channel masks, and overflow semantics. Uses runtime PM/genpd, early platform support, and per-channel IRQs.
- Integration role: `sh_cmt_setup()` maps registers, enables the functional clock, computes an effective count rate, allocates channels, then assigns the first channel to clockevents and the second (or only) channel to the clocksource.
- Risks: this file contains the most intricate reprogramming logic in the set. `FLAG_REPROGRAM`, `FLAG_SKIPEVENT`, wrap detection, and match verification exist to avoid missing events around counter races; correctness depends on subtle ordering and hardware delay assumptions.
- Study notes: single-channel mode multiplexes clocksource and clockevent on one counter and accumulates `total_cycles` in the IRQ path. R-Car Gen2 variants have per-channel start/stop registers and explicit channel clock-enable (`CMCLKE`) handling.
