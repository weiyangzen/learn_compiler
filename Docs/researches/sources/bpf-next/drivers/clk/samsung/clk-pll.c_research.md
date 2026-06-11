# Research: sources/bpf-next/drivers/clk/samsung/clk-pll.c

Source group: `group-001180-f97604a9f6d9`
Grouped report: `Docs/researches/groups/group-001180-f97604a9f6d9_research.md`

## `sources/bpf-next/drivers/clk/samsung/clk-pll.c`
Implements Samsung PLL `clk_ops` variants plus the common registrar `_samsung_clk_register_pll()`. Core pieces are `struct samsung_clk_pll`, table lookup via `samsung_get_pll_settings()`, generic rate selection in `samsung_pll_determine_rate()`, busy-loop lock polling in `samsung_pll_lock_wait()`, and many type-specific `*_recalc_rate()` / `*_set_rate()` handlers keyed by `enum samsung_pll_type`. It depends on MMIO helpers, CCF `clk_hw`, and `struct samsung_pll_rate_table`; integration happens when SoC drivers pass `struct samsung_pll_clock` entries and this file chooses ops, enable/lock bit positions, register offsets, and rate-table copies. Main risks are hardware-specific arithmetic/bitfield differences per PLL family, heavy reliance on descending rate tables, unconditional busy-wait locking, and subtle signed/encoded fractional fields (`kdiv`, `~kdiv+1`, 2’s-complement casts) that are easy to misread during study.
