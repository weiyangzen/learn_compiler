# Research: sources/bpf-next/drivers/vfio/pci/ism/main.c

Source group: `group-003469-799967d488da`
Grouped report: `Docs/researches/groups/group-003469-799967d488da_research.md`

## `sources/bpf-next/drivers/vfio/pci/ism/main.c`
- Purpose: s390-specific VFIO PCI variant for IBM ISM devices, overriding read/write and region layout to avoid MIO instructions and use store-block semantics required by the hardware.
- Important symbols/config: custom 48-bit offset encoding (`ISM_VFIO_PCI_OFFSET_SHIFT`); generated `ism_read{8,16,32,64}` helpers using `__zpci_load`; `ism_vfio_pci_do_io_w()` uses `__zpci_store_block`; custom region info and config/BAR rw dispatch.
- Dependencies/integration: layers on `vfio_pci_core` but overrides key data-path ops; depends on s390 zPCI internals (`struct zpci_dev`, `__zpci_load`, `__zpci_store_block`).
- Risks: write path is page-bound and capped by `zdev->maxstbl`; BAR addressing ABI differs from generic VFIO PCI (`OFFSET_SHIFT` 48 instead of the standard PCI VFIO layout); misuse of MIO would break device access, so the overrides are essential.
- Study notes: this is a good example of a VFIO PCI variant that changes userspace-visible region offsets and access semantics for hardware reasons, not just adds migration or quirks.
