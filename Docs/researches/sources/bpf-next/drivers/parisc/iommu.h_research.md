# Research: sources/bpf-next/drivers/parisc/iommu.h

Source group: `group-002942-83378366cc42`
Grouped report: `Docs/researches/groups/group-002942-83378366cc42_research.md`

## `sources/bpf-next/drivers/parisc/iommu.h`
- Purpose: small helper header for locating per-host-bus IOMMU data and abstracting CCIO resource helpers.
- Important symbols/config: `parisc_walk_tree()` climbs parent devices until it finds `platform_data` carrying `pci_hba_data`; `GET_IOC()` returns the attached `struct ioc *`; CCIO helper declarations fall back to generic resource insertion/allocation macros when `CONFIG_IOMMU_CCIO` is off.
- Dependencies: `struct pci_hba_data` from the PCI/parisc side, generic resource tree, optional CCIO implementation.
- Integration role: glue between bus drivers (`dino`, `eisa`, `hppb`) and the DMA/resource-management backend.
- Risks: caches discovered `platform_data` back into the child device, which is convenient but implicit; fallback macros change behavior significantly depending on config.
- Study notes: useful as the narrow interface layer between bus drivers and CCIO.
