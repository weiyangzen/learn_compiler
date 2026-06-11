# Research: sources/bpf-next/drivers/clk/socfpga/clk-periph-s10.c

Source group: `group-001180-f97604a9f6d9`
Grouped report: `Docs/researches/groups/group-001180-f97604a9f6d9_research.md`

## `sources/bpf-next/drivers/clk/socfpga/clk-periph-s10.c`
Provides reusable peripheral-clock registration backends for Stratix10/N5X/Agilex5 families. Core functions are family-specific rate calculators (`n5x_clk_peri_c_clk_recalc_rate()`, `clk_peri_c_clk_recalc_rate()`, `clk_peri_cnt_clk_recalc_rate()`), `clk_periclk_get_parent()` with bypass handling, and the four constructors `s10_register_periph()`, `n5x_register_periph()`, `s10_register_cnt_periph()`, `agilex5_register_cnt_periph()`. It integrates under the SoC-specific descriptor files; risk areas are differing divider encodings between families and parent resolution that treats any asserted bypass bit as a parent override.
