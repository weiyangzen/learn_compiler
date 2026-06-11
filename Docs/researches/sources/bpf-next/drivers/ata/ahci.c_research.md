# Research: sources/bpf-next/drivers/ata/ahci.c

Source group: `group-001041-39a5d0f31bf5`
Grouped report: `Docs/researches/groups/group-001041-39a5d0f31bf5_research.md`

## `sources/bpf-next/drivers/ata/ahci.c`
- Purpose: PCI AHCI low-level driver for libata. It binds large vendor/device ID tables to per-board capability profiles, applies chipset/system quirks, sets up PCI/MMIO/interrupts/DMA, and activates the generic AHCI engine via libahci/libata helpers.
- Important symbols/config: `ahci_port_info[]` is the main quirk matrix, mapping `board_ids` to `AHCI_HFLAG_*`, ATA flags, and custom `ata_port_operations`. `ahci_pci_tbl[]` is the binding surface. `ahci_pci_driver` wires `probe/remove/shutdown` plus PM. Module params `marvell_enable`, `mobile_lpm_policy`, `mask_port_map`, and `mask_port_ext` are externally visible runtime configuration knobs.
- Dependencies/integration: depends on `ahci.h` types/constants, `ahci_ops`/`ahci_pmp_retry_srst_ops`, libata reset helpers, PCI core, DMI, PM, and optional AHCI remap support (`linux/ahci-remap.h`). `ahci_init_one()` is the integration hub: enable PCI, map BAR, save/patch capabilities, allocate `ata_host`, configure IRQs and DMA masks, then call `ahci_host_activate()`.
- Risks/quirks: heavy reliance on DMI and PCI-ID-specific behavior means regressions are easy when touching flags or tables. Special reset paths (`ahci_vt8251_hardreset`, `ahci_p5wdh_hardreset`, `ahci_avn_hardreset`) encode controller-specific recovery logic. Port-mask parsing from strings is permissive but easy to misconfigure. Intel PCS, Apple MCP89, SB600 DMA width, LPM/suspend quirks, and remapped NVMe detection all change host behavior materially.
- Study notes: follow the probe path in order: device match -> `ahci_pci_save_initial_config()` -> capability-derived `pi.flags` -> host/port initialization -> PM hooks. The most important mental model is that this file is mostly policy/quirk glue around generic AHCI operations defined elsewhere.
