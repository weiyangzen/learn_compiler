# Research: sources/bpf-next/drivers/scsi/mvme147.c

Source group: `group-003245-696fc8fcf11b`
Grouped report: `Docs/researches/groups/group-003245-696fc8fcf11b_research.md`

## `sources/bpf-next/drivers/scsi/mvme147.c`
- Purpose: legacy built-in SCSI host driver for Motorola MVME147 boards using the WD33C93 core plus board-specific DMA and IRQ wiring.
- Important symbols: `mvme147_intr()` dispatches either WD33C93 core interrupts or DMA acknowledgements; `dma_setup()` programs the PCC DMA engine from the current `scsi_pointer`; `mvme147_host_template` binds the generic WD33C93 methods; `mvme147_init()/mvme147_exit()` manage board detection and host registration.
- Dependencies: `wd33c93.h`, board registers from `<asm/mvme147hw.h>`, legacy cache-management helpers, and fixed physical addresses/IRQs.
- Integration role: thin board glue around the generic WD33C93 SCSI core.
- Risks: the DMA path uses old `virt_to_bus()` and manual cache maintenance, so it is tightly coupled to this platform’s memory model. `mvme147_exit()` even notes “Make sure DMA is stopped!” but does not enforce more than freeing IRQs and host state.
- Study notes: nearly everything interesting is board glue; the SCSI protocol engine lives in the shared WD33C93 code.
