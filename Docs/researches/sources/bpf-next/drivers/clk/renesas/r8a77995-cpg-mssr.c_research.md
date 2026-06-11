# Research: sources/bpf-next/drivers/clk/renesas/r8a77995-cpg-mssr.c

Source group: `group-001163-9f1e2ae7cd7f`
Grouped report: `Docs/researches/groups/group-001163-9f1e2ae7cd7f_research.md`

## `sources/bpf-next/drivers/clk/renesas/r8a77995-cpg-mssr.c`
- Purpose: compact Gen3/D3-style CPG/MSSR for `r8a77995`, with unusual fixed-ratio PLL0 derivation.
- Key symbols/config: `PLL0` is modeled as `4/250` relative to `CLK_MAIN`, then split into `PLL0D2/D3/D5`; `PE` and `RCKSEL` helpers are used similarly to `r8a77990`, but the tree is smaller and SD/eMMC coverage is limited to one channel. `LAST_DT_CORE_CLK` is `CPEX`.
- Dependencies: standard Gen3 framework and `r8a77995` binding IDs.
- Integration role: 2-entry `cpg_pll_configs[]` keyed by `MD19`; init selects config and calls `rcar_gen3_cpg_init(..., 0, cpg_mode)`.
- Risks/study notes: the non-intuitive `DEF_FIXED(".pll0", ..., 4, 250)` is the standout detail; tracing downstream frequencies requires paying attention to that inverted-looking ratio.
