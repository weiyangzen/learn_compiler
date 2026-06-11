# Research: sources/bpf-next/drivers/scsi/aic7xxx/aic79xx_osm_pci.c

Source group: `group-003173-402fd471a114`
Grouped report: `Docs/researches/groups/group-003173-402fd471a114_research.md`

## `sources/bpf-next/drivers/scsi/aic7xxx/aic79xx_osm_pci.c`
- Purpose: Linux PCI driver glue for U320 AIC79xx adapters: PCI ID matching, probe/remove, suspend/resume, BAR reservation, register mapping, and IRQ registration.
- Important symbols: `ahd_linux_pci_id_table`; `ahd_linux_pci_dev_probe()` allocates `ahd_softc`, enables the device, sets DMA mask/addressing flags, calls `ahd_pci_config()`, and registers the SCSI host; `ahd_pci_map_registers()` prefers MMIO then falls back to PIO; `ahd_pci_map_int()` requests a shared IRQ.
- Dependencies: Linux PCI core, PM ops, `aic79xx_pci.h` ID macros, shared PCI-core functions such as `ahd_find_pci_device()`, `ahd_pci_config()`, `ahd_pci_test_register_access()`, `ahd_suspend()/resume()`, and Linux ISR `ahd_linux_isr`.
- Integration role: this file is the Linux-facing entry point from PCI enumeration into the portable AIC79xx core; it decides resource mapping mode and hands the initialized controller to `ahd_linux_register_host()`.
- Risks: BAR handling depends on legacy assumptions, especially the comment about BAR index `3` for the second I/O region on 64-bit BAR layouts; MMIO fallback path must cleanly unwind reservations or later removal can mis-handle resources.
- Study notes: read probe flow alongside `aic79xx_pci.c`; this file owns OS resource acquisition, while `aic79xx_pci.c` owns chip-specific setup and validation.
