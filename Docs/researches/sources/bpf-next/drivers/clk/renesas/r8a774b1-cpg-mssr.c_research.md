# Research: sources/bpf-next/drivers/clk/renesas/r8a774b1-cpg-mssr.c

Source group: `group-001163-9f1e2ae7cd7f`
Grouped report: `Docs/researches/groups/group-001163-9f1e2ae7cd7f_research.md`

## `sources/bpf-next/drivers/clk/renesas/r8a774b1-cpg-mssr.c`
- Purpose: Gen3 CPG/MSSR data for `r8a774b1`, very close to `r8a774a1` but modeling a slightly different SoC block inventory.
- Key symbols/config: `r8a774b1_core_clks[]` omits `PLL2` and `Z2` from the internal/DT-exported tree compared with `r8a774a1`; `r8a774b1_mod_clks[]` differs materially in module inventory, e.g. includes `tpu0`, `du3`, `sata0`, and lacks some `a1` blocks.
- Dependencies: same Gen3 stack as other R-Car Gen3 parts, with clock IDs from `r8a774b1-cpg-mssr.h`.
- Integration role: identical init pattern to other mode-pin-driven Gen3 files: read reset mode pins, map to `cpg_pll_configs`, reject prohibited settings, then register via `rcar_gen3_cpg_init`.
- Risks/study notes: easy copy/paste hazard because the topology is nearly identical to `a1/e1/7795/7796`; review module IDs and exported DT clock enums first when comparing variants.
