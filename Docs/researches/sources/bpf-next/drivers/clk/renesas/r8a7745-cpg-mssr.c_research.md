# Research: sources/bpf-next/drivers/clk/renesas/r8a7745-cpg-mssr.c

Source group: `group-001162-7eba49297c5c`
Grouped report: `Docs/researches/groups/group-001162-7eba49297c5c_research.md`

## `sources/bpf-next/drivers/clk/renesas/r8a7745-cpg-mssr.c`
Purpose: r8a7745 Gen2 CPG/MSSR descriptor for a lighter SoC variant with fewer modules and a slightly different PLL0 treatment.

- Important symbols: `cpg_pll_configs[]` includes explicit `PLL0 mult` because `rcar_gen2_cpg_init(..., 3, ...)` uses a different PLL0 divider model; `r8a7745_core_clks[]` exports `z2`, `zg`, `zx`, `zs`, `hp`, etc.; critical modules are RWDT and INTC-SYS.
- Dependencies: Renesas CPG/MSSR and Gen2 helper libraries, mode-pin read helper, DT IDs.
- Integration role: declarative description consumed by the generic framework to register root and module clocks.
- Risks: only mode combinations with `MD19=1` are documented in comments/tables; like other descriptors, all module numbers are fixed ABI and easy to drift from hardware docs if edited carelessly.
- Study notes: mostly parallel to `r8a7742`/`r8a7743`, but with SoC-specific clock inventory and PLL table.
