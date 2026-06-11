# Research: sources/bpf-next/drivers/ata/sata_sx4.c

Source group: `group-001051-8b87ff9c4e9b`
Grouped report: `Docs/researches/groups/group-001051-8b87ff9c4e9b_research.md`

## `sources/bpf-next/drivers/ata/sata_sx4.c`
Purpose: Promise SX4 driver for an unusual architecture where host DMA moves data through on-board DIMM memory before/after the ATA engines touch disks. Important symbols/config: `struct pdc_port_priv`, `struct pdc_host_priv`, DIMM window/page constants, packet builders (`pdc20621_ata_pkt()`, `pdc20621_host_pkt()`), DIMM/I2C/SPD initialization routines, and custom `qc_issue()` plus interrupt sequencing. Dependencies/integration: depends on helpers from `sata_promise.h`, uses `ata_sff_port_ops` rather than standard BMDMA, allocates DIMM-backed packet buffers per port, and activates a custom IRQ handler `pdc20621_interrupt()`. Risks: the flow is explicitly lock-step and slow, much logic is hard-coded to chip 0 and a specific DIMM memory map, ATAPI is disabled in port flags, and correctness depends on multi-stage ATA/HDMA sequencing keyed by controller sequence IDs. Study notes: DMA commands are transformed into SX4-specific packets copied into DIMM MMIO windows, while DIMM startup includes SPD probing, PLL programming, optional test patterns, and ECC zeroing.
