# Research: sources/bpf-next/arch/sparc/include/asm/dma.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/dma.h`
Purpose: SPARC DMA constants and legacy SBUS DMA register definitions. Important symbols: `DMA_CSR/ADDR/COUNT/TEST`, many `DMA_*` control/status bits, burst-size encodings, SPARC32 resource allocation hooks. Dependencies: low-level DMA/driver code. Integration role: shared hardware-definition header for SBUS/ENET/SCSI DMA controllers and generic compile compatibility. Risks/study notes: some bit names alias by device type; same numeric bit can mean different things on different DMA engines.
