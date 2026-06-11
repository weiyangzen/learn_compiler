# Research: sources/bpf-next/drivers/scsi/aic7xxx/aic7xxx_osm_pci.c

Source group: `group-003175-02b13478de3e`
Grouped report: `Docs/researches/groups/group-003175-02b13478de3e_research.md`

## `sources/bpf-next/drivers/scsi/aic7xxx/aic7xxx_osm_pci.c`
- Purpose: Linux PCI driver attachment/removal/suspend/resume layer for aic7xxx PCI HBAs.
- Important symbols/config: `ahc_linux_pci_id_table[]`, `aic7xxx_pci_driver`, `ahc_linux_pci_dev_probe/remove`, `ahc_linux_pci_inherit_flags`, memory-vs-IO mapping helpers, `ahc_pci_map_int()`.
- Dependencies/integration: uses Linux PCI core, `aic7xxx_pci.h` device IDs, and core probe/config path through `ahc_find_pci_device()`, `ahc_alloc()`, `ahc_pci_config()`, `ahc_linux_register_host()`.
- Notable behavior: probe enables bus mastering, negotiates DMA mask including optional 39-bit addressing, configures device through core PCI setup, and for multi-function chips inherits BIOS/primary-channel flags from function 0.
- Risks/study notes: resource mapping prefers MMIO but falls back to PIO after a register-access self-test; removal ordering disables interrupts before `ahc_free`; `ahc_pci_map_int()` returns negated `request_irq` error codes, so callers rely on that convention.
