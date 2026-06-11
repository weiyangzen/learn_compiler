# Research: sources/bpf-next/drivers/clk/ti/clkt_dflt.c

Source group: `group-001194-5f615f852d53`
Grouped report: `Docs/researches/groups/group-001194-5f615f852d53_research.md`

## `sources/bpf-next/drivers/clk/ti/clkt_dflt.c`
Purpose: legacy/default OMAP gate-clock behavior for non-clkctrl clocks, including companion-clock and IDLEST handling. Important symbols are `_wait_idlest_generic()`, `_omap2_module_wait_ready()`, `omap2_clk_dflt_find_companion()`, `omap2_clk_dflt_find_idlest()`, and the exported default ops helpers `omap2_dflt_clk_enable/disable/is_enabled`. Dependencies are the low-level TI ops (`clk_readl`, `clk_writel`, `cm_wait_module_ready`, `cm_split_idlest_reg`) and feature flags such as `cm_idlest_val` or `TI_CLK_DISABLE_CLKDM_CONTROL`. Integration role: `gate.c`, `interface.c`, and composite gate logic reuse these routines to manage classic CM_*CLKEN-style clocks. Risks/study notes: much of the register math is legacy-layout-specific and assumes CM offset relationships; the code explicitly admits some waits belong in module drivers, so odd peripherals may need custom `find_idlest` hooks.
