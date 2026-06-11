# Research: sources/bpf-next/include/linux/bcma/bcma_regs.h

Source group: `group-003744-8c3cf0fbc314`
Grouped report: `Docs/researches/groups/group-003744-8c3cf0fbc314_research.md`

## `sources/bpf-next/include/linux/bcma/bcma_regs.h`
- Purpose: BCMA-wide shared register and address-space definitions.
- Important symbols: shared clock-control/status register `BCMA_CLKCTLST`, common agent registers (`BCMA_IOCTL`, `BCMA_IOST`, reset control/status), PCI config-space offsets for BCMA devices, and large SoC physical address-map constants.
- Dependencies: none beyond inclusion.
- Integration role: used across BCMA core drivers when touching registers shared by many core types or when translating between backplane and host-visible address windows.
- Risks: several definitions are chip- or revision-specific despite living in a “shared” header; consumers still need surrounding feature checks.
- Study notes: this is the common vocabulary layer beneath the per-core headers. The address-map section is especially useful when tracing DMA or flash mappings.
