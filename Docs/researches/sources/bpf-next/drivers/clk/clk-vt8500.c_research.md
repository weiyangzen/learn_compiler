# Research: sources/bpf-next/drivers/clk/clk-vt8500.c

Source group: `group-001099-c1c0a7c5f8c3`
Grouped report: `Docs/researches/groups/group-001099-c1c0a7c5f8c3_research.md`

## `sources/bpf-next/drivers/clk/clk-vt8500.c`
- Purpose: early-boot OF clock registration for VIA/Wondermedia SoCs, covering simple gated clocks, divider clocks, combined gated-divider clocks, and several PLL encoding variants.
- Important symbols/configuration: `clk_device` describes gate/divider clocks driven entirely by DT properties such as `enable-reg`, `enable-bit`, `divisor-reg`, `divisor-mask`; `clk_pll` plus `PLL_TYPE_*` handle VT8500/WM8650/WM8750/WM8850-specific PLL bit layouts; all hardware accesses serialize on the shared `_lock` and busy-wait on PMC status through `vt8500_pmc_wait_busy()`.
- Dependencies/integration: uses direct MMIO (`of_iomap()` or legacy `ioremap()`), `CLK_OF_DECLARE()` for boot-time registration, and `of_clk_add_hw_provider()`/`clk_hw_register_clkdev()` instead of platform-driver probing.
- Risks: `vtwm_pll_determine_rate()` does not return errors from the PLL search helpers; on failure it writes the negative errno into unsigned `req->rate` and still returns `0`; several init error paths leak allocated clock structs because they return without freeing after partial validation failures.
- Study notes: divisor clocks have an SDMMC-specific encoding where bit 5 implies a fixed `/64` predivider; PLL rate search differs sharply by family, with WM8750/WM8850 using brute-force search and VT8500/WM8650 using smaller closed-form or semi-exhaustive calculations.
