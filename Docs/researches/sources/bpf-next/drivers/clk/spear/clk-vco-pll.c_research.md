# Research: sources/bpf-next/drivers/clk/spear/clk-vco-pll.c

Source group: `group-001182-d5d6afad7206`
Grouped report: `Docs/researches/groups/group-001182-d5d6afad7206_research.md`

## `sources/bpf-next/drivers/clk/spear/clk-vco-pll.c`
Purpose: combined VCO/PLL implementation for SPEAr, where VCO programs mode/M/N and PLL programs post-divider `P`, with shared enable/lock hardware.

Important symbols/configuration: `pll_calc_rate()` is the core formula engine for both VCO and PLL views; `clk_register_vco_pll()` registers up to three related clocks: optional gate, VCO clock, and PLL clock; `clk_pll_ops` forces `CLK_SET_RATE_PARENT`; register bit definitions cover normal and dithered modes plus lock/enable fields.

Dependencies: Linux CCF/MMIO and SPEAr `clk.h`.

Integration role: main programmable root-clock primitive for `spear1310_clock.c` and `spear1340_clock.c`, which instantiate multiple VCO/PLL pairs from it.

Risks/study notes: VCO and PLL are tightly coupled, so parent/rate behavior depends on both objects being registered consistently; `clk_pll_round_rate_index()` assumes ordered rate tables; some error paths return `ERR_PTR(-ENOMEM)` even when the underlying failure cause is different.
