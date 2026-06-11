# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/goya_regs.h

Source group: `group-001008-e4efd870c6e1`
Grouped report: `Docs/researches/groups/group-001008-e4efd870c6e1_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/goya_regs.h`
Aggregate include header for Goya register and mask definitions. It pulls in the block map, many generated per-unit reg headers, selected mask headers, and defines a handful of extra absolute register aliases and convenience addresses.

Important symbols are mostly imported, but the locally defined constants matter: `mmPCIE_DBI_DEVICE_ID_VENDOR_ID_REG`, `mmPCIE_DBI_MSIX_DOORBELL_OFF`, several `SYNC_MNGR_*` offsets, and `mmGIC_DISTRIBUTOR__5_GICD_SETSPI_NSR`. Dependencies are broad and visible through the large include list; this header is the integration nexus for the ASIC register namespace. Risks: include-order matters because downstream headers may rely on prior definitions; the file mixes generated includes with handwritten aliases, so regeneration tooling may not manage the whole surface. Study note: if code includes only one Goya register header, this is likely it.
