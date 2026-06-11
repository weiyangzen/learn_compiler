# Research: sources/bpf-next/drivers/clk/renesas/r8a77470-cpg-mssr.c

Source group: `group-001162-7eba49297c5c`
Grouped report: `Docs/researches/groups/group-001162-7eba49297c5c_research.md`

## `sources/bpf-next/drivers/clk/renesas/r8a77470-cpg-mssr.c`
Purpose: r8a77470 Gen2 CPG/MSSR descriptor with a smaller clock/module set and a different PLL configuration matrix.

- Important symbols: `r8a77470_core_clks[]` includes `sdh/sd0/sd1/qspi/rcan` plus fixed clocks like `z2`, `zx`, `zs`, `zb3`; `r8a77470_mod_clks[]` maps the SoC’s available peripherals; `cpg_pll_configs[]` documents the valid mode-pin combinations and marks one as invalid.
- Dependencies: Renesas CPG/MSSR framework, Gen2 helper, mode-pin read helper, DT clock IDs.
- Integration role: another data-only SoC frontend for the shared CPG/MSSR infrastructure.
- Risks: “prohibited setting” is represented by an empty table entry but not explicitly rejected before `rcar_gen2_cpg_init()` is called; module set is reduced relative to sibling SoCs, so driver reuse assumptions can be wrong.
- Study notes: useful contrast with the larger Gen2 descriptor files: same framework, thinner inventory, different PLL math.
