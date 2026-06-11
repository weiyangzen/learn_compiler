# Research: sources/bpf-next/drivers/scsi/mvsas/mv_64xx.h

Source group: `group-003245-696fc8fcf11b`
Grouped report: `Docs/researches/groups/group-003245-696fc8fcf11b_research.md`

## `sources/bpf-next/drivers/scsi/mvsas/mv_64xx.h`
- Purpose: register map and small data-structure header for the 64xx family.
- Important symbols: BAR register enums (`MVS_GBL_CTL`, `MVS_PCS`, `MVS_INT_*`), PCI config registers, vendor-specific PHY register addresses, `MAX_LINK_RATE` fixed at `SAS_LINK_RATE_3_0_GBPS`, and `struct mvs_prd`.
- Dependencies: Linux types and SAS link-rate enums from includers.
- Integration role: supplies the constants used by `mv_64xx.c` and shared chip helpers.
- Risks: `struct mvs_prd` is a wire/DMA layout contract, so its exact field order matters. The register enums expose the 64xx split-port MMIO layout that shared helpers depend on.
- Study notes: compare this header with `mv_94xx.h` to see how the dispatch layer hides family-specific register topology.
