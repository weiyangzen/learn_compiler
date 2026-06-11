# Research: sources/bpf-next/drivers/clk/renesas/r8a77990-cpg-mssr.c

Source group: `group-001163-9f1e2ae7cd7f`
Grouped report: `Docs/researches/groups/group-001163-9f1e2ae7cd7f_research.md`

## `sources/bpf-next/drivers/clk/renesas/r8a77990-cpg-mssr.c`
- Purpose: Gen3 E3-style CPG/MSSR for `r8a77990`, closely related to `r8a774c0`.
- Key symbols/config: fixed synthetic `PLL0` at `x100`, derived `PLL0D*` clocks, `PE`-based companion clocks, read-only `RINT/OCO` handling, and `DEF_FIXED_RPCSRC_E3`. Mode-pin selection depends only on `MD19`.
- Dependencies: Gen3 CPG helpers and `r8a77990` DT binding constants.
- Integration role: init is minimal: choose one of two PLL3 ratios, call `rcar_gen3_cpg_init(..., 0, cpg_mode)`, and publish the clock/module arrays.
- Risks/study notes: compare against `r8a774c0` to understand what changes are true SoC differences versus the shared E3-family clock architecture; modules differ more than the init logic.
