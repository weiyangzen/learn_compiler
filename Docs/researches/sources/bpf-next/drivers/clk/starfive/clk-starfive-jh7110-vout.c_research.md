# Research: sources/bpf-next/drivers/clk/starfive/clk-starfive-jh7110-vout.c

Source group: `group-001184-0ab927903c09`
Grouped report: `Docs/researches/groups/group-001184-0ab927903c09_research.md`

## `sources/bpf-next/drivers/clk/starfive/clk-starfive-jh7110-vout.c`
- Purpose: JH7110 video-output domain clock driver with runtime PM and shared reset handling.
- Important symbols/configuration: `jh7110_voutclk_data[]` covers display controller, DSI, DPHY, and HDMI-related clocks; `jh7110_vout_top_clks[]` bulk-acquires upstream source clocks; probe powers the domain, deasserts top reset, registers clocks, then exports `rst-vo`.
- Dependencies/integration: imports top clocks from SYSCRG and uses the same generic JH71x0 registration pattern as ISP.
- Risks/study notes: runtime PM is mandatory to make MMIO and resets valid; external parent name table must stay aligned with `JH7110_VOUTCLK_*` constants.
