# Research: sources/bpf-next/drivers/clk/renesas/r8a77965-cpg-mssr.c

Source group: `group-001163-9f1e2ae7cd7f`
Grouped report: `Docs/researches/groups/group-001163-9f1e2ae7cd7f_research.md`

## `sources/bpf-next/drivers/clk/renesas/r8a77965-cpg-mssr.c`
- Purpose: Gen3 CPG/MSSR for `r8a77965`, a feature-reduced derivative of the `7796/7795` family.
- Key symbols/config: same overall H3/M3-style `PLL0/1/3/4` structure, but no `PLL2`/`Z2`; module inventory is trimmed and includes a `dab` clocked block. `cpg_pll_configs[]` and init logic match the common 16-entry Gen3 table.
- Dependencies: plain Gen3 clock framework and DT binding IDs.
- Integration role: standard `rcar_rst_read_mode_pins` -> reject prohibited setting -> `rcar_gen3_cpg_init(CLK_EXTALR, ...)` flow, with no runtime fixups.
- Risks/study notes: because it is close to `r8a774b1` and `r8a7796`, careful diffing of module IDs and DT-visible clocks matters more than the common init path.
