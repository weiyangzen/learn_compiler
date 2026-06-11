# Research: sources/bpf-next/drivers/devfreq/imx-bus.c

Source group: `group-001256-9a950456fd41`
Grouped report: `Docs/researches/groups/group-001256-9a950456fd41_research.md`

## `sources/bpf-next/drivers/devfreq/imx-bus.c`
- Generic i.MX bus devfreq driver: uses OPP-based rate changes on a bus clock, exports current clock rate, and defaults to the `userspace` governor.
- Important symbols: `imx_bus_target()` picks an OPP then calls `dev_pm_opp_set_rate()`; `imx_bus_init_icc()` optionally spawns a matching interconnect provider child based on the compatible’s associated driver name; `imx_bus_exit()` removes OPP table and unregisters that child.
- Integration/risk notes: clock is intentionally not explicitly enabled because some side buses may stay off; absence of active monitoring means policy is entirely userspace-driven unless governor is changed later; ICC registration errors are nonfatal only in the sense they unwind probe.
