# Research: sources/bpf-next/drivers/clk/renesas/rcar-gen3-cpg.c

Source group: `group-001164-fe2f00bda19d`
Grouped report: `Docs/researches/groups/group-001164-fe2f00bda19d_research.md`

## `sources/bpf-next/drivers/clk/renesas/rcar-gen3-cpg.c`
- Purpose: R-Car Gen3 clock registration backend. It mixes fixed-factor clocks with custom PLL, Z/ZG, R clock, MDSEL/RCKSEL, SD/SDH, and RPC-family handling.
- Important symbols: custom `cpg_pll_clk` with runtime multiplier changes through `CPG_PLL0CR/PLL2CR`; custom `cpg_z_clk`; use of shared helpers from `rcar-cpg-lib.c`; init globals `cpg_pll_config`, `cpg_clk_extalr`, `cpg_mode`, `cpg_quirks`.
- Dependencies/integration: plugs into `renesas-cpg-mssr`; imports `rcar-cpg-lib.h` for SD/RPC and notifier support; SoC quirk `RCKCR_CKSEL` changes how RCLK parent selection is initialized and preserved.
- Behavioral notes: `rcar_gen3_cpg_clk_register()` is a large type switch that interprets descriptor `parent`, `div`, `offset`, and sometimes high/low 16-bit packing to choose parents/dividers from mode pins or RCKCR state.
- Risks/study notes: several paths depend on boot-time strap bits (`cpg_mode`) or preprogrammed register values; bugs here are often configuration-sensitive rather than universal.
