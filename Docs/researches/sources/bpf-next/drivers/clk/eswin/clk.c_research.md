# Research: sources/bpf-next/drivers/clk/eswin/clk.c

Source group: `group-001101-061f4724f938`
Grouped report: `Docs/researches/groups/group-001101-061f4724f938_research.md`

## `sources/bpf-next/drivers/clk/eswin/clk.c`
Purpose: reusable ESWIN clock helper library implementing platform init, PLL math/programming, custom divider behavior, and bulk registration helpers.

Important symbols/configuration: `eswin_clk_init()`, PLL masks, `eswin_calc_pll()`, `clk_pll_set_rate()/recalc_rate()/determine_rate()`, bulk register helpers for fixed-rate/fixed-factor/pll/mux/divider/gate, private divider support via `ESWIN_PRIV_DIV_MIN_2`, `eswin_register_clkdiv()`, and generic `eswin_clk_register_clks()` dispatcher.

Dependencies: common clock framework parent-data registration APIs, MMIO polling, kernel math helpers, `common.h` structures/macros.

Integration role: shared backend for ESWIN SoC descriptions; it converts static descriptor tables into registered `clk_hw` objects and stores them into the onecell array.

Risks: `eswin_clk_init()` converts any `devm_platform_ioremap_resource()` error into `-EINVAL`, losing the real cause; custom PLL/divider math assumes specific hardware formulas and uses no explicit range validation beyond caller-provided min/max; `eswin_clk_bestdiv()` ignores its `flags` parameter except through later clamping, so “closest” selection may not reflect private constraints perfectly until adjusted.

Study notes: there are two divider implementations: stock common-clock divider registration for plain cases and `eswin_register_clkdiv()` for private behavior like minimum divisor 2.
