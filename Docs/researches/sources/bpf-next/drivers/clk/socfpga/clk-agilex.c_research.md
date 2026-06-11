# Research: sources/bpf-next/drivers/clk/socfpga/clk-agilex.c

Source group: `group-001180-f97604a9f6d9`
Grouped report: `Docs/researches/groups/group-001180-f97604a9f6d9_research.md`

## `sources/bpf-next/drivers/clk/socfpga/clk-agilex.c`
Describes and registers the Agilex and eASIC N5X clock manager using static parent-data arrays and custom registration helpers. Key content is the extensive free-clock mux parent tables, PLL/peripheral/gate descriptor arrays, paired init flows `agilex_clkmgr_init()` and `n5x_clkmgr_init()`, and match-driven probe dispatch. It depends on `stratix10-clk.h` helper types/functions like `agilex_register_pll()`, `s10_register_periph()`, and `n5x_register_pll()`; integration role is SoC topology assembly and provider publication. Risks are mostly descriptor complexity and duplication: Agilex vs N5X choose different helper types for some clocks, but share many tables that must remain ID-compatible.
