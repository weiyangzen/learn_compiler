# Research: sources/bpf-next/drivers/soc/fsl/Makefile

Source group: `group-003286-74b610b5932a`
Grouped report: `Docs/researches/groups/group-003286-74b610b5932a_research.md`

## `sources/bpf-next/drivers/soc/fsl/Makefile`
- Purpose: build routing for Freescale/NXP SoC drivers in this subtree.
- Important symbols/config: wires `qbman/`, `qe/`, `rcpm.o`, `guts.o`, `dpio/`, and `dpaa2-console.o` behind their Kconfig symbols.
- Dependencies/integration: directory-level composition for all visible FSL SoC blocks.
- Risks: none beyond config fan-out.
