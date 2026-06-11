# Research: sources/bpf-next/drivers/clk/renesas/r8a7791-cpg-mssr.c

Source group: `group-001163-9f1e2ae7cd7f`
Grouped report: `Docs/researches/groups/group-001163-9f1e2ae7cd7f_research.md`

## `sources/bpf-next/drivers/clk/renesas/r8a7791-cpg-mssr.c`
- Purpose: Gen2 CPG/MSSR for `r8a7791`, with runtime fixup support for `r8a7793` compatibility.
- Key symbols/config: `r8a7791_core_clks[]` is `__initdata` and mutable; init scans the array and changes `R8A7791_CLK_ZG` divider from 3 to 5 when `of_device_is_compatible(..., "renesas,r8a7793-cpg-mssr")`. Module list extends serial coverage (`scifa3-5`) and some GPIOs beyond the base `7791` subset.
- Dependencies: adds `<linux/of.h>` for compatibility probing; otherwise same Gen2 infrastructure as `r8a7790`.
- Integration role: standard mode-pin decode into `cpg_pll_configs`, plus one-time DT-compatible-specific clock-tree mutation before `rcar_gen2_cpg_init`.
- Risks/study notes: mutating a global core clock array in init is subtle; it works because the array is non-const `__initdata`, but it makes this file variant-sensitive in a way most others are not. This is the main study point.
