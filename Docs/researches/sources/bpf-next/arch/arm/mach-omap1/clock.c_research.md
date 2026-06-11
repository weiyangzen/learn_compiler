# Research: sources/bpf-next/arch/arm/mach-omap1/clock.c

Source group: `group-000700-3c22856cfd09`
Grouped report: `Docs/researches/groups/group-000700-3c22856cfd09_research.md`

## `sources/bpf-next/arch/arm/mach-omap1/clock.c`
Purpose: OMAP1 clock framework implementation on top of CCF, including enable/disable, recalc/set/round logic, legacy rate tables, idle control, and some UART/ext-clock special cases. Important symbols: spinlocks protecting shared registers, `verify_ckctl_value()`, `calc_dsor_exp()`, multiple `omap1_*_recalc/set/round` helpers, generic gate helpers, DSP-domain wrappers, `omap1_clk_gate_ops`, `omap1_clk_rate_ops`, `omap1_clk_full_ops`, and `dummy_ck`. Dependencies: register macros from `clock.h`/OMAP IO headers, shared OMAP SRAM reprogramming, CCF interfaces, SoC/board detection. Integration role: this is the behavior engine behind the static clock tree defined in `clock_data.c`. Risks/study notes: heavy use of magic register semantics and legacy direct MMIO; several comments note misfits with modern CCF design, especially UART clock mode handling.
