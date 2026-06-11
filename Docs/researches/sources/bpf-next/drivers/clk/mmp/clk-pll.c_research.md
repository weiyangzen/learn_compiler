# Research: sources/bpf-next/drivers/clk/mmp/clk-pll.c

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mmp/clk-pll.c`
- Purpose: implements read-only PLL rate calculation for MMP2/MMP3 family PLLs, with optional enable bits, default fallback rate, programmable feedback/reference dividers, and MMP3 post-divider decoding.
- Important symbols: `struct mmp_clk_pll`; `mmp_clk_pll_is_enabled()` treats `default_rate > 0` as an always-available fallback; `mmp_clk_pll_recalc_rate()` contains separate formulas for MMP2 vs MMP3.
- Dependencies/integration: `mmp_register_pll_clks()` consumes `struct mmp_param_pll_clk` tables from SoC init files and stores clocks by ID into `mmp_clk_unit`.
- Risks/study notes: MMP3 post-divider lookup trusts a 3-bit index into a 9-element constant table; MMP2 path hardcodes only `refdiv == 3` or `4` as valid and logs an error otherwise, returning zero.
