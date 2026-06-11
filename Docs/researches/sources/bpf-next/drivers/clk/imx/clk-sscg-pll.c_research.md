# Research: sources/bpf-next/drivers/clk/imx/clk-sscg-pll.c

Source group: `group-001105-3168e0f97c48`
Grouped report: `Docs/researches/groups/group-001105-3168e0f97c48_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-sscg-pll.c`
- Purpose: SSCG PLL implementation for i.MX8M-style PLLs with multi-stage divider search and bypass modes.
- Important symbols: `clk_sscg_pll_setup`, `clk_sscg_pll`, large search helpers (`clk_sscg_divr1_lookup`, `clk_sscg_divf1_lookup`, `clk_sscg_divr2_lookup`, etc.), `clk_sscg_pll_determine_rate()`, and constructor `imx_clk_hw_sscg_pll()`.
- Dependencies: `clk.h`, bitfield helpers, polling on lock, hardware-specific constraints for reference/VCO/output frequency windows.
- Integration role: generic backend used by SoC drivers such as `clk-imx8mq.c` for SYS3/DRAM/VIDEO2 PLL-style outputs.
- Risks/study notes: determine-rate is search-based and can choose among `PLL_BYPASS2`, `PLL_BYPASS1`, or full PLL mode; the search keeps best error in `fout_error`, so approximation behavior matters for consumers expecting exact rates; rate math is the main study target here.
