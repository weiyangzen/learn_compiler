# Research: sources/bpf-next/drivers/clk/ti/dpll3xxx.c

Source group: `group-001194-5f615f852d53`
Grouped report: `Docs/researches/groups/group-001194-5f615f852d53_research.md`

## `sources/bpf-next/drivers/clk/ti/dpll3xxx.c`
Purpose: OMAP3/4-era non-core DPLL runtime control, including lock/bypass/stop transitions, frequency programming, autoidle management, x2-rate calculation, context save/restore, and some SoC errata workarounds. Important symbols are `_omap3_noncore_dpll_lock/bypass/stop`, `omap3_noncore_dpll_program()`, `omap3_noncore_dpll_determine_rate()`, `omap3_clkoutx2_recalc()`, and special-case handlers like `omap3_dpll4_set_rate()` and `omap3_dpll5_apply_errata()`. Dependencies are `clkt_dpll.c`’s rounded `last_rounded_*` values plus low-level register ops and feature flags. Integration role: these functions back most `clk_ops` chosen in `dpll.c` for classic non-core DPLLs. Risks/study notes: programming sequences are hardware-sensitive and include errata-specific branches like i810 and DM3730 advisory 2.1; several flows assume parent 0 is ref and parent 1 is bypass, so DT parent ordering is ABI-relevant.
