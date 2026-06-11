# Research: sources/bpf-next/drivers/clk/ti/clkt_dpll.c

Source group: `group-001194-5f615f852d53`
Grouped report: `Docs/researches/groups/group-001194-5f615f852d53_research.md`

## `sources/bpf-next/drivers/clk/ti/clkt_dpll.c`
Purpose: generic DPLL rate computation primitives shared by OMAP2/3/4-era TI DPLL implementations. Core logic is `_dpll_test_fint()` to validate internal Fint ranges, `_dpll_test_mult()` to quantize multipliers safely below target, `_omap2_dpll_is_in_bypass()`, `omap2_init_dpll_parent()`, `omap2_get_dpll_rate()`, and `omap2_dpll_determine_rate()`. Dependencies are `struct dpll_data` fields populated by `dpll.c` and feature ranges from `ti_clk_features`. Integration role: higher-level DPLL drivers use this to decide parent selection and program `last_rounded_m/n/rate` before hardware writes. Risks/study notes: rate rounding mutates `dd->min_divider`/`max_divider` during search, so the search path has side effects; bypass detection is feature-table-driven and wrong masks would corrupt both rate calculation and parent selection.
