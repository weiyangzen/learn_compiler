# Research: sources/bpf-next/arch/powerpc/platforms/powernv/pci.c

Source group: `group-000847-40d65bb474c9`
Grouped report: `Docs/researches/groups/group-000847-40d65bb474c9_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/pci.c`
- Purpose: common PowerNV PCI helpers for slot/power APIs, config-space access through OPAL, EEH-aware config checking, PHB diagnostic dump formatting, top-level PCI init, and iommu-table allocation.
- Important symbols/config: exported APIs `pnv_pci_get_slot_id()`, `pnv_pci_get_device_tree()`, `pnv_pci_get_presence_state()/get_power_state()/set_power_state()`, config ops `pnv_pci_cfg_read()/write()`, `pnv_pci_ops`, `pnv_pci_dump_phb_diag_data()`, `pnv_pci_init()`.
- Dependencies: OPAL PCI config/power/device-tree APIs, EEH framework, PHB-specific diagnostic record layouts (`OpalIoPhb*ErrorData`), PowerNV PHB initialization routines from `pci-ioda.c`.
- Integration role: provides the generic `pci_ops` used by PowerNV host bridges and dispatches platform PCI initialization based on compatible PHB nodes.
- Risks: config-read error handling relies on EEH state checks and magic all-ones values; slot ID lookup walks DT parents and mixes node refcount drops in-loop, so it is subtle to audit.
- Study notes: `pnv_pci_init()` explicitly disables PCIe portbus services on PowerNV to avoid conflicts with firmware/platform assumptions.
