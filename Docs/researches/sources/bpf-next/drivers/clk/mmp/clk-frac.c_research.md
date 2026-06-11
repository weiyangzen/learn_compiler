# Research: sources/bpf-next/drivers/clk/mmp/clk-frac.c

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mmp/clk-frac.c`
- Purpose: implements an M/N “factor” clock type where output rate is derived from a numerator/denominator table and a hardware factor field.
- Important symbols: `struct mmp_clk_factor`, `struct mmp_clk_factor_masks`, `clk_factor_ops`; `clk_factor_init()` validates current hardware state against `ftbl[]` and forces table entry 0 plus `enable_mask` if invalid.
- Dependencies/integration: uses raw MMIO via `readl_relaxed/writel_relaxed`; exported constructor `mmp_clk_register_factor()` is used by MMP SoC clock init files for UART/I2S PLL-style clocks.
- Risks/study notes: `determine_rate()` assumes `ftbl` is ordered by ascending effective output rate; `recalc_rate()` returns `0` if denominator reads as zero; locking is optional and caller-supplied.
