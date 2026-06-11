# Research: sources/bpf-next/drivers/clk/renesas/rcar-gen2-cpg.c

Source group: `group-001164-fe2f00bda19d`
Grouped report: `Docs/researches/groups/group-001164-fe2f00bda19d_research.md`

## `sources/bpf-next/drivers/clk/renesas/rcar-gen2-cpg.c`
- Purpose: generation-specific clock registration backend for R-Car Gen2, building fixed-factor, custom Z, RCAN, ADSP, and SD-related clocks from `cpg_core_clk` descriptors plus PLL/mode configuration captured at init.
- Important symbols: custom clock implementations `cpg_z_clk`, `cpg_rcan_clk_register()`, `cpg_adsp_clk_register()`, clock-type switch in `rcar_gen2_cpg_clk_register()`, and init-time globals `cpg_pll_config`, `cpg_pll0_div`, `cpg_mode`, `cpg_quirks`.
- Dependencies/integration: called from generic `renesas-cpg-mssr` flow via `rcar_gen2_cpg_clk_register`; uses local helper header `rcar-gen2-cpg.h` and SoC quirk matching through `soc_device_match`.
- Behavioral notes: Z clock retuning requires a KICK sequence with polling; SD/SDH clocks are divider-table based; `CLK_TYPE_GEN2_QSPI` chooses divisor from mode pins; `PLL0` may come from config or hardware register depending on SoC.
- Risks/study notes: global init state must be set before registration; quirk `SD_SKIP_FIRST` mutates SD divider table selection for one SoC, so debugging wrong SD rates should start with `cpg_mode` and matched quirks.
