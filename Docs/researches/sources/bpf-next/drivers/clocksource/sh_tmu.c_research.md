# Research: sources/bpf-next/drivers/clocksource/sh_tmu.c

Source group: `group-001197-e3ac64099124`
Grouped report: `Docs/researches/groups/group-001197-e3ac64099124_research.md`

## `sources/bpf-next/drivers/clocksource/sh_tmu.c`
- Purpose: SuperH TMU driver supporting both clockevents and clocksources across classic SH and SH3 register layouts.
- Important symbols: `enum sh_tmu_model`, `struct sh_tmu_channel`, `sh_tmu_enable()/disable()`, `sh_tmu_set_next()`, `sh_tmu_clocksource_read()`, `sh_tmu_register_clockevent()`, `sh_tmu_register_clocksource()`.
- Dependencies/configuration: platform or OF data provides model/channel count; uses runtime PM/genpd, shared `TSTR`, and `"fck"` clock. First channel becomes clockevent, second becomes clocksource.
- Integration role: `sh_tmu_setup()` enables the clock long enough to determine `rate = clk_get_rate()/4`, maps registers, allocates channels, and registers each selected role.
- Risks: clocksource and clockevent can share enable state through `enable_count`, so suspend/resume and role transitions must preserve reference counting; only one clocksource channel is registered even if more exist.
- Study notes: the hardware is a down-counter; clocksource reads `TCNT ^ 0xffffffff` to produce an increasing value. Periodic events reload `TCOR`, oneshot events leave `TCOR` at `0xffffffff`.
