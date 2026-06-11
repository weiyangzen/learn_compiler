# Research: sources/bpf-next/drivers/clk/renesas/r8a7796-cpg-mssr.c

Source group: `group-001163-9f1e2ae7cd7f`
Grouped report: `Docs/researches/groups/group-001163-9f1e2ae7cd7f_research.md`

## `sources/bpf-next/drivers/clk/renesas/r8a7796-cpg-mssr.c`
- Purpose: Gen3 CPG/MSSR for `r8a7796` (M3-W/W+), derived from `r8a7795` with per-compatible module fixups.
- Key symbols/config: near-clone of the H3-style tree, but `r8a7796_mod_clks[]` is mutable `__initdata`. `r8a77961_mod_nullify[]` lists `MOD_CLK_ID(617)` (`FCPCI0`) for removal on `renesas,r8a77961-cpg-mssr`.
- Dependencies: adds `<linux/of.h>` and uses `mssr_mod_nullify()` from the common MSSR layer.
- Integration role: after normal mode-pin validation, init conditionally nullifies unsupported module clocks for the `r8a77961` compatible, then calls `rcar_gen3_cpg_init`.
- Risks/study notes: this is another variant-mutation file; the important pattern is adjusting the module-stop table, not the core clock tree. Compare with `r8a7791`, which mutates the core clock dividers instead.
