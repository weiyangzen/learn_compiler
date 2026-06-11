# Research: sources/bpf-next/drivers/clk/mmp/clk-mix.c

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mmp/clk-mix.c`
- Purpose: implements combined mux+divider clocks where parent selection and divider programming must be updated atomically or via SoC-specific “frequency change” sequencing.
- Important symbols: `struct mmp_clk_mix`, `struct mmp_clk_mix_reg_info`, `mmp_clk_mix_ops`; internal helpers `_set_rate()`, `_get_div[_val]()`, `_get_mux[_val]()`, and table filter `_filter_clk_table()`. Three hardware variants are modeled as `MMP_CLK_MIX_TYPE_V1/V2/V3`.
- Dependencies/integration: constructor `mmp_clk_register_mix()` clones optional rate tables and mux tables; used by MMP SDH/CCIC/PXA1908 APMU clock trees.
- Risks/study notes: table-less search scans every parent/divider combination; `_set_rate()` busy-waits only 50 iterations for V2 frequency change completion and returns `-EBUSY` on timeout; correctness depends on caller-populated `reg_info` and optional tables being internally consistent.
