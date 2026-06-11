# Research: sources/bpf-next/drivers/clk/renesas/r8a7795-cpg-mssr.c

Source group: `group-001163-9f1e2ae7cd7f`
Grouped report: `Docs/researches/groups/group-001163-9f1e2ae7cd7f_research.md`

## `sources/bpf-next/drivers/clk/renesas/r8a7795-cpg-mssr.c`
- Purpose: flagship Gen3 CPG/MSSR for `r8a7795` (H3 family), serving as a template for many later Gen3 SoC files.
- Key symbols/config: full `PLL0-4` clock tree, rich module list spanning display, video, DRIF, USB, CSI, HDMI, IMR, audio, and storage. `r8a7795_denylist[]` blacklists `r8a7795` `ES1.*` revisions via `soc_device_match()`.
- Dependencies: adds `<linux/sys_soc.h>` for revision filtering; otherwise standard Gen3 clock/reset stack.
- Integration role: init first panics on denylisted revisions, then performs the usual mode-pin decode and prohibited-setting rejection before calling `rcar_gen3_cpg_init`.
- Risks/study notes: the deliberate `panic()` is unusual for clock drivers and exists to prevent unsupported silicon from booting with potentially unsafe clocks. This file is the most important Gen3 reference implementation in the set.
