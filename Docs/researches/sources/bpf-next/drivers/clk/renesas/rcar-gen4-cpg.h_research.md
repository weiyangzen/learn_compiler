# Research: sources/bpf-next/drivers/clk/renesas/rcar-gen4-cpg.h

Source group: `group-001164-fe2f00bda19d`
Grouped report: `Docs/researches/groups/group-001164-fe2f00bda19d_research.md`

## `sources/bpf-next/drivers/clk/renesas/rcar-gen4-cpg.h`
- Purpose: interface/header for R-Car Gen4 CPG backend.
- Important symbols: `enum rcar_gen4_clk_types`, helper macros for SD/MDSEL/OSC/PLL/Z descriptor creation, `struct rcar_gen4_cpg_pll_config`, and exported register offsets used by SoC tables.
- Dependencies/integration: consumed by Gen4 SoC CPG table files and by `rcar-gen4-cpg.c`.
- Study notes: the enum highlights Gen4’s main additions over Gen3: fractional PLL types and SDSRC clock support.
