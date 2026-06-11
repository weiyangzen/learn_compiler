# Research: sources/bpf-next/drivers/devfreq/exynos-bus.c

Source group: `group-001256-9a950456fd41`
Grouped report: `Docs/researches/groups/group-001256-9a950456fd41_research.md`

## `sources/bpf-next/drivers/devfreq/exynos-bus.c`
- Exynos generic bus DVFS driver: consumes one or more `devfreq-event` providers, scales bus rate via OPP, and optionally exposes an interconnect child device; supports both `simple_ondemand` and `passive` governor modes depending on whether a parent `devfreq` phandle exists.
- Important symbols: macro-generated `exynos_bus_enable_edev`/`disable_edev`/`set_event`; `exynos_bus_get_dev_status()` uses the maximum load among attached event devices and applies `ratio` saturation scaling; `exynos_bus_target()` resolves an OPP then calls `dev_pm_opp_set_rate()`.
- Integration/risk notes: parent mode requires regulators and `devfreq-events` phandles, passive mode requires another devfreq instance from DT; busy-time calculation is heuristic (`load_count * 100 / ratio`) rather than normalized by `total_count`; probe error paths must unwind OPP/regulator state and can defer if event providers are not yet registered.
