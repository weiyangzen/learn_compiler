# Research: sources/bpf-next/drivers/clk/socfpga/clk-pll-s10.c

Source group: `group-001180-f97604a9f6d9`
Grouped report: `Docs/researches/groups/group-001180-f97604a9f6d9_research.md`

## `sources/bpf-next/drivers/clk/socfpga/clk-pll-s10.c`
Implements reusable PLL constructors and rate formulas for Stratix10, Agilex, N5X, and the special boot clock. Key symbols are the three rate calculators (`clk_pll_recalc_rate()`, `agilex_clk_pll_recalc_rate()`, `n5x_clk_pll_recalc_rate()`), `clk_boot_clk_recalc_rate()`, parent readers, `prepare` hooks that deassert reset, and constructors `s10_register_pll()`, `agilex_register_pll()`, `n5x_register_pll()`, `agilex5_register_pll()`. It is the low-level backend used by Agilex/Stratix descriptor files; risks are family-specific register-layout differences and a suspicious `clk_boot_get_parent()` bit extraction that returns a masked value rather than a normalized index.
