# Research: sources/bpf-next/drivers/clk/renesas/r8a7742-cpg-mssr.c

Source group: `group-001162-7eba49297c5c`
Grouped report: `Docs/researches/groups/group-001162-7eba49297c5c_research.md`

## `sources/bpf-next/drivers/clk/renesas/r8a7742-cpg-mssr.c`
Purpose: r8a7742 CPG/MSSR descriptor file for a Gen2 R-Car SoC.

- Important symbols: `r8a7742_core_clks[]` mixes `DEF_INPUT`, `DEF_BASE`, `DEF_FIXED`, and `DEF_DIV6P1`; `r8a7742_mod_clks[]` enumerates module-to-core clock bindings; `r8a7742_crit_mod_clks[]` marks watchdog and GIC clocks critical; `r8a7742_cpg_mssr_init()` selects PLL config from mode pins.
- Dependencies: `renesas-cpg-mssr.h`, `rcar-gen2-cpg.h`, DT binding IDs, `rcar_rst_read_mode_pins()`.
- Integration role: feeds the generic Renesas CPG/MSSR framework with SoC-specific topology and initialization parameters.
- Risks: PLL tables are mode-pin dependent and assume the documented matrix is exhaustive; many module clocks reference each other via `MOD_CLK_ID`, so binding IDs are part of the internal ABI.
- Study notes: representative Gen2 descriptor: mostly declarative, with only a small init callback.
