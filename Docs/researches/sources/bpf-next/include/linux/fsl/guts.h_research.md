# Research: sources/bpf-next/include/linux/fsl/guts.h

Source group: `group-003758-9554b61eab0a`
Grouped report: `Docs/researches/groups/group-003758-9554b61eab0a_research.md`

## `sources/bpf-next/include/linux/fsl/guts.h`
Purpose: register layout and helper macros for Freescale GUTS/RCPM SoC control blocks.
Key symbols/config: large packed `struct ccsr_guts`, PMUX/DMACR/CLKDVDR bit macros, PPC86xx helper functions `guts_set_dmacr()` / `guts_set_pmuxcr_dma()`, and `struct ccsr_rcpm_v1/v2` low-power register maps.
Dependencies/integration: SoC/platform code, DMA muxing, pinmux, low-power and clock control.
Risks/study notes: comments warn that not all registers exist on all chips; consumers must know their SoC variant. Access helpers use big-endian MMIO update patterns, so direct raw writes elsewhere would be risky.
