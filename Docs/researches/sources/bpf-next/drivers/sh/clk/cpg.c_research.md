# Research: sources/bpf-next/drivers/sh/clk/cpg.c

Source group: `group-003284-ee5fe7a4b241`
Grouped report: `Docs/researches/groups/group-003284-ee5fe7a4b241_research.md`

## `sources/bpf-next/drivers/sh/clk/cpg.c`
- Purpose: helper implementations for SH Clock Pulse Generator blocks: MSTP gates, divider clocks, reparentable dividers, and FSI divider clocks.
- Key symbols/config: `sh_clk_mstp_register()`, `sh_clk_div[4|6]_register*()`, `sh_clk_fsidiv_register()`; ops tables `sh_clk_mstp_clk_ops`, `sh_clk_div_*_ops`; `CPG_CKSTP_BIT` gate semantics.
- Dependencies/integration: extends the core clock framework in [`core.c`](sources/bpf-next/drivers/sh/clk/core.c), expects `struct clk` fields like `enable_reg`, `status_reg`, `parent_table`, `div_mask`, and `arch_flags` to be prepopulated by platform code.
- Risks: `sh_clk_div_register_ops()` allocates one freq-table slab for all clocks and never frees it here; `sh_clk_div4_set_parent()` uses a documented heuristic (`CLK_ENABLE_ON_INIT`) instead of an explicit parent selector; low-level `__raw_*` access is used in FSI-DIV path.
- Study notes: MSTP is simple bit gating; the divider helpers are more interesting because they rebuild cpufreq-style tables dynamically from divisor/multiplier metadata.
