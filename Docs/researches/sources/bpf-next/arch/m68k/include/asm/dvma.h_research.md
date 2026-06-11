# Research: sources/bpf-next/arch/m68k/include/asm/dvma.h

Source group: `group-000759-0360fa175d3a`
Grouped report: `Docs/researches/groups/group-000759-0360fa175d3a_research.md`

## `sources/bpf-next/arch/m68k/include/asm/dvma.h`
- Sun m68k DVMA support header. It exposes core mapping/allocation APIs, then splits into Sun3 and Sun3x variants with different address translation macros, DVMA regions, and on Sun3x a large set of SBus DMA register/bit definitions plus helper macros.
- Integration role is DMA address translation and onboard SCSI/ethernet DMA control. Risks/study notes: the Sun3x section pulls in sparc-named types/macros (`Linux_SBus_DMA`, `sparc_dma_*`) and relies on external helpers not declared here, so it is a cross-arch heritage interface rather than a clean m68k-only abstraction.
