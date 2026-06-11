# Research: sources/bpf-next/drivers/edac/edac_pci.h

Source group: `group-001280-b1d6f6d90999`
Grouped report: `Docs/researches/groups/group-001280-b1d6f6d90999_research.md`

## `sources/bpf-next/drivers/edac/edac_pci.h`
- Purpose: public PCI-side EDAC definitions, controller structure, helper register writers, and exported API declarations.
- Important symbols: `struct edac_pci_ctl_info`, `struct edac_pci_counter`, `to_edac_pci_ctl_work()`, inline `pci_write_bits8/16/32()`, controller lifecycle APIs.
- Dependencies: Linux PCI/device/kobject/workqueue headers and `linux/edac.h`; contents are only active under `CONFIG_PCI`.
- Integration role: defines the object that `edac_pci.c` and PCI-aware chipset drivers exchange, including sysfs kobject storage and poll worker state.
- Risks: `name` buffer sizing depends on `EDAC_DEVICE_NAME_LEN`; callers of `edac_pci_alloc_ctl_info()` pass an arbitrary name string, so overly long names depend on the allocator-side `snprintf()` behavior.
- Study notes: the bit-masked PCI config writers are reused by older chipset drivers to clear status bits without clobbering unrelated fields.
