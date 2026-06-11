# Research: sources/bpf-next/drivers/clk/nuvoton/clk-ma35d1.c

Source group: `group-001117-91d504e8cff7`
Grouped report: `Docs/researches/groups/group-001117-91d504e8cff7_research.md`

## `sources/bpf-next/drivers/clk/nuvoton/clk-ma35d1.c`
- Purpose: main MA35D1 clock controller probe; instantiates the SoC’s fixed sources, PLLs, muxes, dividers, gates, and publishes a `clk_hw_onecell_data`.
- Important symbols: huge register-offset block, parent-data arrays for each mux family, helper wrappers (`ma35d1_clk_mux`, `ma35d1_clk_divider`, etc.), `ma35d1_get_pll_setting()`, `ma35d1_clocks_probe()`.
- Dependencies: platform MMIO resource mapping, DT property `"nuvoton,pll-mode"`, dt-binding indices from `nuvoton,ma35d1-clk.h`, helper submodules for PLL and ADC divider.
- Integration role: central assembler for the entire MA35D1 clock tree; uses `devm_of_clk_add_hw_provider()` to expose all indices to consumers.
- Risks: very large monolithic probe with many registrations and no explicit per-clock error checks, so a failed helper returning `ERR_PTR` may propagate into later parent relationships unnoticed until consumer lookup/use. `ma35d1_clk_divider_pow2()` passes `CLK_DIVIDER_POWER_OF_TWO` in the flags slot where registration flags are normally expected, which is correct for this API but easy to misread.
- Study notes: the design heavily uses `clk_parent_data` with firmware names, so DT/provider naming consistency is critical. PLL modes are configured from DT strings, one per PLL, before any clock registration.
