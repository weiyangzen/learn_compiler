# Research: sources/bpf-next/drivers/scsi/aic94xx/aic94xx_hwi.h

Source group: `group-003176-5cf88011176b`
Grouped report: `Docs/researches/groups/group-003176-5cf88011176b_research.md`

## `sources/bpf-next/drivers/scsi/aic94xx/aic94xx_hwi.h`
Purpose: central internal data-model header describing the adapter, address spaces, PHY descriptors, DMA tokens, SCB wrappers, sequencer bookkeeping, and helper APIs for allocation/indexing/freeing. Important symbols are `struct asd_ha_struct`, `struct asd_seq_data`, `struct asd_ascb`, `struct hw_profile`, iteration macros `for_each_sequencer`/`for_each_phy`, DMA helpers `asd_alloc_coherent`/`asd_free_coherent`, and transaction-context helpers `asd_tc_index_get/find/release`. Dependencies are `interrupt.h`, `pci.h`, `dma-mapping.h`, libsas, and the SAS hardware layout header; integration role is the shared internal ABI for nearly every `.c` file in this subset. Risk/study note: `asd_tc_index_find()` trusts the hardware-supplied index without bounds checking, and list-based free helpers assume clean ownership, so corruption in done-list data would propagate directly into internal bookkeeping.
