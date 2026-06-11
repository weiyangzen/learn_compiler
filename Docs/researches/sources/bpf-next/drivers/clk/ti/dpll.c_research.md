# Research: sources/bpf-next/drivers/clk/ti/dpll.c

Source group: `group-001194-5f615f852d53`
Grouped report: `Docs/researches/groups/group-001194-5f615f852d53_research.md`

## `sources/bpf-next/drivers/clk/ti/dpll.c`
Purpose: DT-driven construction layer for TI DPLL clocks across OMAP2/3/4/5, DRA7, AM3/AM4. It selects appropriate `clk_ops` variants, populates `struct dpll_data` templates from static per-compatible definitions, resolves control/idlest/mult-div/autoidle/SSC registers from DT, and registers either full DPLL clocks or x2 output clocks. Integration role: this file is the glue between raw DT nodes and the lower-level algorithms in `clkt_dpll.c`, `dpll3xxx.c`, and `dpll44xx.c`. Important symbols are `_register_dpll()`, `_register_dpll_x2()`, `of_ti_dpll_setup()`, and the many `CLK_OF_DECLARE()` entries for specific compatibles. Risks/study notes: parent clocks are mandatory and missing parents trigger retry scheduling rather than hard failure; the meaning/order of `reg` entries changes for OMAP2 core DPLLs vs newer blocks, so compatible-specific templates are essential.
