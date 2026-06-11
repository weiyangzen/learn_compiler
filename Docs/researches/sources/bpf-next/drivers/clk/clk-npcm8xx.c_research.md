# Research: sources/bpf-next/drivers/clk/clk-npcm8xx.c

Source group: `group-001097-fa3acff996f8`
Grouped report: `Docs/researches/groups/group-001097-fa3acff996f8_research.md`

## `sources/bpf-next/drivers/clk/clk-npcm8xx.c`
- Purpose: read-only common-clock driver for Nuvoton NPCM8xx; it assumes boot firmware already programmed the clock tree and only recalculates/export current rates.
- Key symbols/config: register/bitfield definitions for `CLKSEL`, `CLKDIV*`, `PLLCON*`; topology is table-driven through `npcm8xx_pll_clks`, `npcm8xx_muxes`, `npcm8xx_pre_divs`, and `npcm8xx_divs`; `npcm8xx_clk_pll_recalc_rate()` derives PLL output from `INDV/FBDV/OTDV1/OTDV2`.
- Dependencies/integration/risks: auxiliary-bus probe consumes `struct npcm_clock_adev` base MMIO and publishes a `clk_hw_onecell_data` keyed by `NPCM8XX_NUM_CLOCKS`; static globals like `clk_base` and temporary `hw_*` dividers imply single-instance assumptions; the regular divider-registration loop never stores `div_data->hw`, unlike pre-dividers, so later internal reuse of those `hw`s would be fragile.
