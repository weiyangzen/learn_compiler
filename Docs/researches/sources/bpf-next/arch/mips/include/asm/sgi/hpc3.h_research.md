# Research: sources/bpf-next/arch/mips/include/asm/sgi/hpc3.h

Source group: `group-000782-28e18359cf15`
Grouped report: `Docs/researches/groups/group-000782-28e18359cf15_research.md`

## `sources/bpf-next/arch/mips/include/asm/sgi/hpc3.h`
- Purpose: register and descriptor definitions for SGI HPC3 DMA/SCSI/Ethernet/PIO controller blocks.
- Key symbols: `struct hpc_dma_desc`, per-engine register structs (`hpc3_pbus_dmacregs`, `hpc3_scsiregs`, `hpc3_ethregs`), top-level `struct hpc3_regs`, many control/status bitfields, and globals `hpc3c0/hpc3c1`.
- Dependencies/integration/risk: integrates DMA-capable SGI peripheral drivers and platform init via `sgihpc_init()`. Risks are register-width/alignment assumptions and descriptor ownership bits; comments note odd hardware quirks such as split IRQ status reliability.
