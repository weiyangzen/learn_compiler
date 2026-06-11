# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4a/clock-shx3.c

Source group: `group-000881-0c9b2aeef55a`
Grouped report: `Docs/researches/groups/group-000881-0c9b2aeef55a_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/clock-shx3.c`
SH-X3 clock-tree registration for the legacy SH clock framework. It defines `extal_clk` as the external root clock, `pll_clk` with a fixed `x72` multiplier via `pll_recalc()`, FRQMR1-backed `div4_clks[]` for CPU/bus/DDR/peripheral domains, and `mstp_clks[]` for module stop gating on `MSTPCR0/1`; `lookups[]` exposes these names to drivers through `clkdev`. Dependencies are the SH clock helpers/macros (`SH_CLK_DIV4`, `SH_CLK_MSTP32`, `sh_clk_div4_register`, `sh_clk_mstp_register`) plus hard-coded register addresses. Main risk is board- or stepping-specific mismatch: clock rates, divisors, and MSTP bit assignments are all static, and `pll_clk` assumes an invariant multiplier.
