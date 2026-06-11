# Research: sources/bpf-next/drivers/clk/starfive/clk-starfive-jh7110-isp.c

Source group: `group-001184-0ab927903c09`
Grouped report: `Docs/researches/groups/group-001184-0ab927903c09_research.md`

## `sources/bpf-next/drivers/clk/starfive/clk-starfive-jh7110-isp.c`
- Purpose: JH7110 ISP-domain clock driver with runtime PM and reset handling.
- Important symbols/configuration: `jh7110_ispclk_data[]` models local clocks; `jh7110_isp_top_clks[]` bulk-acquires upstream sys clocks; probe enables runtime PM/power, deasserts shared resets, registers clocks, then exposes reset controller `rst-isp`.
- Dependencies/integration: consumes top clocks from SYSCRG by name, uses PM runtime, shared reset controls, and generic `jh71x0_clk_get`.
- Risks/study notes: error path manually drops runtime PM state; clocks are only meaningful while the power domain is on, so suspend/resume correctness depends on `clk_bulk_*` and PM callbacks.
