# Research: sources/bpf-next/arch/powerpc/platforms/powernv/pci-ioda-tce.c

Source group: `group-000847-40d65bb474c9`
Grouped report: `Docs/researches/groups/group-000847-40d65bb474c9_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/pci-ioda-tce.c`
- Purpose: implements TCE/IOMMU table allocation, multilevel TCE traversal, map/unmap helpers, and iommu-table/group link management for PowerNV IODA PHBs.
- Important symbols/config: `pnv_ioda_parse_tce_sizes()`, `pnv_pci_setup_iommu_table()`, `pnv_tce()`, `pnv_tce_build()/free()/get()/xchg()`, `pnv_pci_ioda2_table_alloc_pages()/free_pages()`, `pnv_pci_link_table_and_group()` and unlink counterpart.
- Dependencies: generic IOMMU/TCE structures, OF property `"ibm,supported-tce-sizes"`, node-local page allocation, PowerNV table-group bookkeeping.
- Integration role: lower-level memory-management backend used by `pci-ioda.c` to back DMA windows and VFIO/user-managed tables.
- Risks: multilevel allocation/free is recursive and depends on embedded read/write flag bits in child pointers; allocation failure paths are careful but intricate; some APIs assume `index - it_offset` is valid.
- Study notes: `it_userspace` can mirror the hardware table for userspace ownership; direct vs indirect table sizing is computed from window size, page shift, and levels.
