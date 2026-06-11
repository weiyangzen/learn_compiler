# Research: sources/bpf-next/drivers/clk/samsung/clk-pll.h

Source group: `group-001180-f97604a9f6d9`
Grouped report: `Docs/researches/groups/group-001180-f97604a9f6d9_research.md`

## `sources/bpf-next/drivers/clk/samsung/clk-pll.h`
Defines the Samsung PLL type universe, compile-time rate helper macros, and `struct samsung_pll_rate_table`. Important symbols are `enum samsung_pll_type`, `PLL_RATE` / `PLL_VALID_RATE`, family-specific table-entry builders like `PLL_35XX_RATE`, `PLL_4600_RATE`, `PLL_A9FRACO_RATE`, and the descending-order note for rate tables. It is the shared contract between SoC clock descriptions and `clk-pll.c`; the main study point is that the macros encode exact arithmetic and use `BUILD_BUG_ON_ZERO` to reject mismatched hardcoded frequencies at compile time.
