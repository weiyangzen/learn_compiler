# Research: sources/bpf-next/drivers/ata/sata_vsc.c

Source group: `group-001051-8b87ff9c4e9b`
Grouped report: `Docs/researches/groups/group-001051-8b87ff9c4e9b_research.md`

## `sources/bpf-next/drivers/ata/sata_vsc.c`
Purpose: MMIO/libata driver for the Vitesse VSC7174 and Intel-branded equivalent 4-port SATA controller. Important symbols/config: per-port MMIO layout in `vsc_sata_setup_port()`, custom interrupt bit definitions, `vsc_sata_tf_load()` syncing `ATA_NIEN` into the controller’s interrupt mask, and `vsc_sata_interrupt()` which decodes 8-bit per-port status slices. Dependencies/integration: builds on `ata_bmdma_port_ops`, requests BAR 0, optionally enables MSI, and uses a custom IRQ handler because interrupt semantics are not standard SFF. Risks: 64-bit DMA is intentionally avoided, error-class interrupts either freeze or abort the port immediately, `lost_interrupt` support is disabled, and spurious or device-removal interrupt values are only logged/ignored. Study notes: probe also clears upstream descriptor/data buffer registers and forces per-port LED mode by writing PCI config offset `0x98`.
