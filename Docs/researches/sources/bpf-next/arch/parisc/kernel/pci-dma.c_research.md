# Research: sources/bpf-next/arch/parisc/kernel/pci-dma.c

Source group: `group-000804-404d12144bf7`
Grouped report: `Docs/researches/groups/group-000804-404d12144bf7_research.md`

## `sources/bpf-next/arch/parisc/kernel/pci-dma.c`
- Purpose: dynamic DMA mapping support for PA-RISC 1.1 systems without I/O TLB hardware, using uncached kernel mappings and a software-managed virtual mapping area.
- Important symbols/configuration: uncached page-table builders (`map_pte_uncached`, `map_pmd_uncached`, `map_uncached_pages`, unmap counterparts), resource-map allocator/free logic (`pcxl_alloc_range`, `pcxl_free_range`), init/proc reporting, and DMA hooks `arch_dma_alloc`, `arch_dma_free`, `arch_sync_dma_for_device`, `arch_sync_dma_for_cpu`. Feature is effectively gated by `boot_cpu_data.cpu_type == pcxl || pcxl2`.
- Dependencies: page-table APIs, `pdtlb()`/TLB purge macros, cache flush helpers, `PCXL_DMA_MAP_SIZE`, `DMA_CHUNK_SIZE`, procfs, and physical/virtual address conversion helpers.
- Integration role: supplies arch DMA allocation/sync callbacks for older PA-RISC PCI platforms, mapping normal pages into an uncached alias region so devices can DMA coherently enough without hardware translation.
- Risks: allocator only handles requests up to 32 pages and panics on exhaustion or oversized requests; bitmap math is compact but nontrivial; uncached mapping install/removal is manual and TLB-sensitive; CPU-type gating means callers must not assume availability on newer CPUs.
- Study notes: the distinctive design is a software bitmap over a reserved alias range plus explicit uncached PTE creation. The procfs stats make it easier to inspect allocator pressure on affected systems.
