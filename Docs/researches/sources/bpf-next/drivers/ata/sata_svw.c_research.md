# Research: sources/bpf-next/drivers/ata/sata_svw.c

Source group: `group-001051-8b87ff9c4e9b`
Grouped report: `Docs/researches/groups/group-001051-8b87ff9c4e9b_research.md`

## `sources/bpf-next/drivers/ata/sata_svw.c`
Purpose: ServerWorks/Apple K2 SATA MMIO driver covering 4-port and 8-port variants plus BAR-layout differences. Important symbols/config: K2-specific flags (`K2_FLAG_SATA_8_PORTS`, `K2_FLAG_NO_ATAPI_DMA`, `K2_FLAG_BAR_POS_3`), custom taskfile read/load using 16-bit accesses, `k2_sata_check_atapi_dma()`, and OF-backed `show_info` support in the SCSI host template. Dependencies/integration: uses `ata_bmdma_port_ops`, generic `ata_bmdma_interrupt`, PCI BAR-selected MMIO regions, and optional Open Firmware node lookup for user-visible port metadata. Risks: ATAPI DMA is whitelist-based and otherwise forced off, DMA start ordering is carefully inverted to avoid controller data corruption, and probe assumes a fixed per-port MMIO stride across board IDs. Study notes: `k2_sata_setup_port()` lays out a fully MMIO-backed ATA register block, and reset hooks explicitly clear DMA start before delegating to libata reset helpers.
