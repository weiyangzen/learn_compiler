# Research: sources/bpf-next/drivers/char/agp/parisc-agp.c

Source group: `group-001082-1326850bae7a`
Grouped report: `Docs/researches/groups/group-001082-1326850bae7a_research.md`

## `sources/bpf-next/drivers/char/agp/parisc-agp.c`
- Purpose: PA-RISC HP Quicksilver/Pluto AGP GART driver built on top of the SBA IOMMU page directory.
- Important symbols: `parisc_agp_info`; fixed-size bridge driver `parisc_agp_driver`; IOMMU-backed GATT operations `parisc_agp_create_gatt_table()`, `parisc_agp_insert_memory()`, `parisc_agp_mask_memory()`, `parisc_agp_tlbflush()`; platform discovery `agp_ioc_init()`, `agp_lba_init()`, `parisc_agp_setup()`.
- Dependencies: PA-RISC platform headers (`parisc-device.h`, `ropes.h`), IOC/LBA MMIO registers, SBA page-directory format, and generic AGP alloc/free helpers.
- Integration role: adapts an existing IOMMU mapping area into an AGP aperture rather than allocating a standalone chipset GATT; uses a fake PCI bridge device for registration.
- Risks: relies on reserved SBA cookie validation and specific Pluto/Quicksilver topology; I/O page size can differ from CPU page size, so insert/remove expand one Linux page into multiple IO PDIR entries; endianness and cache-sync details are architecture-critical.
- Study notes: this is one of the clearest examples where AGP is effectively layered on an IOMMU, not a standalone AGP GART implementation.
