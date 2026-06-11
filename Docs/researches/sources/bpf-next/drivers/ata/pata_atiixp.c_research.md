# Research: sources/bpf-next/drivers/ata/pata_atiixp.c

Source group: `group-001046-fd23f97d7a22`
Grouped report: `Docs/researches/groups/group-001046-fd23f97d7a22_research.md`

## `sources/bpf-next/drivers/ata/pata_atiixp.c`
- Purpose/integration: ATI/AMD IXP PCI PATA driver for libata BMDMA, with custom UDMA start/stop bookkeeping and optional dummy secondary port handling.
- Key symbols/config: `atiixp_set_pio_timing()` and `atiixp_set_dmamode()` program a small ATI timing register block under `atiixp_lock`; `atiixp_bmdma_start()/stop()` toggle per-device UDMA-control bits around DMA transactions; `atiixp_cable_detect()` follows BIOS-programmed UDMA mode heuristics, with a DMI override for boards using onboard PATA-to-SATA bridges.
- Risks/study notes: cable detection is indirect rather than physical; SB600 (`PCI_DEVICE_ID_ATI_IXP600_IDE`) disables the secondary port by substituting `ata_dummy_port_info`; mode programming assumes the global spinlock is sufficient for both channels.
