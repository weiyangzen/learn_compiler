# Research: sources/bpf-next/drivers/clk/renesas/r8a7743-cpg-mssr.c

Source group: `group-001162-7eba49297c5c`
Grouped report: `Docs/researches/groups/group-001162-7eba49297c5c_research.md`

## `sources/bpf-next/drivers/clk/renesas/r8a7743-cpg-mssr.c`
Purpose: r8a7743/r8a7744 Gen2 CPG/MSSR descriptor with a compatible-specific tweak for the ZG divider.

- Important symbols: `r8a7743_core_clks[]` is `__initdata` rather than `const` because `r8a7743_cpg_mssr_init()` may mutate `R8A7743_CLK_ZG` divisor to `5` for `r8a7744`; `r8a7743_mod_clks[]` and `r8a7743_crit_mod_clks[]` describe module clocks and critical modules.
- Dependencies: Renesas CPG/MSSR framework, Gen2 CPG helper, OF compatible matching, mode-pin read helper.
- Integration role: supplies the shared framework with topology plus a small runtime specialization for the R8A7744 variant.
- Risks: in-place mutation of a global initdata clock table based on compatible; long module-clock table means binding mismatches are easy to introduce; mode-dependent PLL config remains external to the table via callback.
- Study notes: good example of one descriptor serving two close compatibles with a single divisor override.
