# Research: sources/bpf-next/drivers/clk/starfive/clk-starfive-jh7110-aon.c

Source group: `group-001184-0ab927903c09`
Grouped report: `Docs/researches/groups/group-001184-0ab927903c09_research.md`

## `sources/bpf-next/drivers/clk/starfive/clk-starfive-jh7110-aon.c`
- Purpose: JH7110 always-on clock/reset controller for low-power domains like GMAC0, OTPC, and RTC.
- Important symbols/configuration: `jh7110_aonclk_data[]` defines local div/mux/gate clocks; probe registers clocks, adds an OF provider, then calls `jh7110_reset_controller_register(priv, "rst-aon", 1)`.
- Dependencies/integration: depends on generic JH71x0 core and shared JH7110 reset-registration helper.
- Risks/study notes: reset controller creation is coupled to successful clock registration; external parent naming must match DT exactly for GMAC/RTC paths.
