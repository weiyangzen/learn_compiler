# Research: sources/bpf-next/drivers/ata/sata_rcar.c

Source group: `group-001051-8b87ff9c4e9b`
Grouped report: `Docs/researches/groups/group-001051-8b87ff9c4e9b_research.md`

## `sources/bpf-next/drivers/ata/sata_rcar.c`
Purpose: platform/libata low-level driver for Renesas R-Car SATA controllers across Gen1/2/3 variants. Important symbols/config: `struct sata_rcar_priv`, per-generation PHY init (`sata_rcar_gen1_phy_init()`, `sata_rcar_gen2_phy_init()`), custom SFF/BMDMA hooks in `sata_rcar_port_ops`, OF match table `sata_rcar_match`, and PM callbacks that mix runtime PM with host suspend/resume. Dependencies/integration: uses `libata`, platform resources/MMIO, device tree compatibles, and `ata_host_activate()` with one port wired by `sata_rcar_setup_port()`. Risks: DMA SG addresses are explicitly truncated to 32-bit, register ACK polling is tight and only logs on timeout, Gen3 skips explicit PHY init, and many ATA byte/word register accesses are done via 32-bit MMIO semantics. Study notes: interrupt handling is split between SATA core status (`SATAINTSTAT`) and ATAPI DMA status; resume/restore paths differ, with `restore` fully rebuilding port/controller state.
