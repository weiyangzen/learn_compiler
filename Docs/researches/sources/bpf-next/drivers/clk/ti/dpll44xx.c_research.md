# Research: sources/bpf-next/drivers/clk/ti/dpll44xx.c

Source group: `group-001194-5f615f852d53`
Grouped report: `Docs/researches/groups/group-001194-5f615f852d53_research.md`

## `sources/bpf-next/drivers/clk/ti/dpll44xx.c`
Purpose: OMAP4-specific DPLL extensions, mainly REGM4XEN-aware rate calculation/rate determination and gate-control helper ops for DPLL outputs. `clkhwops_omap4_dpllmx` manipulates gate-control bits in a `clksel_reg`, `omap4_dpll_regm4xen_recalc()` multiplies by 4 when the hardware bit is set, and `omap4_dpll_regm4xen_determine_rate()` retries rate solving with target/4 when plain solving fails. Integration role: `dpll.c` uses these ops for OMAP4/5/DRA7 M4XEN-capable DPLLs and x2-style outputs. Dependencies are the generic DPLL rounder and `struct dpll_data` fields such as `last_rounded_m4xen`/`last_rounded_lpmode`. Risks/study notes: low-power-mode eligibility is derived heuristically from rounded values; any mismatch between template masks and actual silicon will produce wrong rates without compile-time checks.
