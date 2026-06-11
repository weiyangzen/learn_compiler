# Research: sources/bpf-next/drivers/parisc/sba_iommu.c

Source group: `group-002943-7a6f813ed82c`
Grouped report: `Docs/researches/groups/group-002943-7a6f813ed82c_research.md`

## `sources/bpf-next/drivers/parisc/sba_iommu.c`
- Purpose: SBA/IOC IOMMU and DMA-mapping implementation for PA-RISC Astro/Ike/Reo/Pluto-class systems.
- Important symbols/config:
  `sba_ops` is the `dma_map_ops` implementation: single-buffer map/unmap, SG map/unmap, alloc/free, and `dma_supported`.
  `sba_search_bitmap()`, `sba_alloc_range()`, and `sba_free_range()` manage IOVA space via a bitmap over the PDIR.
  `sba_io_pdir_entry()` writes one hardware PDIR entry including coherence index bits.
  `sba_mark_invalid()` invalidates PDIR entries and issues IOC purge commands.
  `sba_ioc_init()` and `sba_ioc_init_pluto()` size IOVA space, allocate/program the PDIR, and configure IBASE/IMASK/TCNFG.
  `sba_hw_init()` discovers IOC instances and configures rope/IOC registers.
  `sba_get_iommu()`, `sba_directed_lmmio()`, and `sba_distributed_lmmio()` are cross-file helpers consumed by LBA code.
- Dependencies:
  DMA API, scatterlist/iommu helper library, parisc device model, PAT/PDC detection, low-level MMIO, procfs.
- Integration role: the PA-RISC DMA translation backend paired with PCI host bridge code such as `lba_pci.c`; it owns IOVA allocation and PDIR programming for PCI devices.
- Risks:
  extremely hardware-specific with multiple revision workarounds, including PA8700 “Piranha” placement constraints;
  resource exhaustion panics the kernel;
  macros and delayed-free behavior make correctness hard to audit;
  several debug/sanity paths are compile-time only.
- Study notes:
  start with `sba_driver_callback()`, `sba_hw_init()`, `sba_common_init()`, then follow `sba_map_single()`/`sba_unmap_phys()` and SG variants;
  Pluto/ZX1 differs materially because firmware preprograms a safe IOVA window;
  `/proc/bus/runway/sba_iommu*` or `/proc/bus/mckinley/sba_iommu*` expose runtime state when procfs is enabled.
