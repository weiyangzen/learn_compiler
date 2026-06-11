# Research: sources/bpf-next/drivers/clk/renesas/r8a77980-cpg-mssr.c

Source group: `group-001163-9f1e2ae7cd7f`
Grouped report: `Docs/researches/groups/group-001163-9f1e2ae7cd7f_research.md`

## `sources/bpf-next/drivers/clk/renesas/r8a77980-cpg-mssr.c`
- Purpose: Gen3 CPG/MSSR for `r8a77980`, using a smaller clock tree with an OCO-backed selectable `r` clock.
- Key symbols/config: no `PLL0` in the visible core clock enum; core outputs are mostly fixed `s0/s1/s2/s3` derivatives plus a single SD channel, `RPC`, and `DEF_GEN3_MDSEL("r", ..., 29, CLK_EXTALR, ..., CLK_OCO, ...)`. PLL configs depend only on mode pins 14/13.
- Dependencies: standard Gen3 framework plus `<linux/sys_soc.h>` included but not used in visible code.
- Integration role: init directly selects a 4-entry PLL config and calls `rcar_gen3_cpg_init`; there is no prohibited-setting check in this file.
- Risks/study notes: the selectable `r` clock and reduced SD/PCIe/IMP-centric module set make this a good example of a narrower automotive/vision SoC clock map.
