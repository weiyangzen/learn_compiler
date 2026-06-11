# Research: sources/bpf-next/drivers/clk/renesas/rcar-gen2-cpg.h

Source group: `group-001164-fe2f00bda19d`
Grouped report: `Docs/researches/groups/group-001164-fe2f00bda19d_research.md`

## `sources/bpf-next/drivers/clk/renesas/rcar-gen2-cpg.h`
- Purpose: interface/header for R-Car Gen2 CPG backend.
- Important symbols: `enum rcar_gen2_clk_types`, PLL config struct `rcar_gen2_cpg_pll_config`, and exported init/registration prototypes.
- Dependencies/integration: extends the generic `CLK_TYPE_CUSTOM` space used by `cpg_core_clk` descriptors in SoC-specific tables.
- Study notes: the header shows which clock behaviors Gen2 supports natively; anything outside this enum must be implemented elsewhere.
