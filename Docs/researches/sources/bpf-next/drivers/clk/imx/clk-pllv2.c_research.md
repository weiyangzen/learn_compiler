# Research: sources/bpf-next/drivers/clk/imx/clk-pllv2.c

Source group: `group-001105-3168e0f97c48`
Grouped report: `Docs/researches/groups/group-001105-3168e0f97c48_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-pllv2.c`
- Purpose: programmable PLLv2 implementation used on MX5-era hardware with explicit MFN/MFD/OP registers and lock polling.
- Important symbols: register/bit defines for `MXC_PLL_DP_*`, rate helpers `__clk_pllv2_recalc_rate()` and `__clk_pllv2_set_rate()`, and lifecycle ops `prepare/unprepare`.
- Dependencies: raw MMIO access, `asm/div64.h`, CCF.
- Integration role: reusable PLL helper that supports rate recalculation, rate rounding, programming, and lock wait.
- Risks/study notes: `__clk_pllv2_set_rate()` fixes `mfd` to `999999`, so precision policy is hardcoded; lock timeout is only 1 ms total; code uses older `__raw_readl/__raw_writel` style.
