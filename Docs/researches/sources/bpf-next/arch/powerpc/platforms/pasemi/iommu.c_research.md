# Research: sources/bpf-next/arch/powerpc/platforms/pasemi/iommu.c

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pasemi/iommu.c`
Purpose: early IOMMU implementation for the PA Semi IOB address-translation hardware.

Important symbols/configuration: page geometry (`IOBMAP_PAGE_SHIFT`), IOB register offsets, custom `iommu_table_ops` (`iobmap_build/free`), table setup, PCI DMA setup callbacks, `iob_init()` allocating L2 tables + dummy page and programming L1 entries/translation window, and `iommu_init_early_pasemi()` which enables it unless disabled.

Dependencies: memblock, generic PPC IOMMU framework, PA Semi PCI controller ops, firmware feature checks, MMIO access.

Integration role: installs the DMA translation backend for PA Semi PCI devices, with special bypass for the DMA engine unless forced or under LPAR.

Risks: early-boot only, hard-coded IOB MMIO base, and lots of raw register programming. Translation invalidation is per-entry and potentially expensive. The 2G window and table allocation are fixed-size assumptions. If `CONFIG_PPC_PASEMI_IOMMU` is off, behavior is silently skipped.

Study notes: focus on how `iommu_table_iobmap` is exposed via `set_iommu_table_base()` and how the DMA-engine exception is encoded in `pci_dma_dev_setup_pasemi()`.
