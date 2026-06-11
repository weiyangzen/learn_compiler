# Research: sources/bpf-next/drivers/clk/bcm/clk-iproc.h

Source group: `group-001094-1135f0e3bc6f`
Grouped report: `Docs/researches/groups/group-001094-1135f0e3bc6f_research.md`

## `sources/bpf-next/drivers/clk/bcm/clk-iproc.h`
- Purpose: shared data model and flags for iProc PLL and derived-clock drivers.
- Important symbols/configuration: `IPROC_CLK_*` feature flags, `struct iproc_pll_vco_param`, `struct iproc_pll_ctrl`, `struct iproc_clk_ctrl`, and the nested register-description structs (`iproc_clk_reg_op`, `iproc_pll_reset_ctrl`, `iproc_pll_dig_filter_ctrl`, etc.). `bit_mask(width)` is the core local helper used throughout the implementation.
- Dependencies: Linux kernel/CCF/DT headers only; no logic besides declarations and macros.
- Integration role: ABI-like contract between the generic engine in `clk-iproc-pll.c` and SoC tables in `clk-ns2.c`, `clk-nsp.c`, `clk-sr.c`.
- Risks: `bit_mask(width)` uses `(1 << width) - 1`, so width values near word size would be unsafe; correctness relies entirely on SoC tables populating offsets/shifts/widths consistently.
- Study notes: treat this as the schema for every iProc clock descriptor. Understanding the flags explains most of the branches in `clk-iproc-pll.c`.
