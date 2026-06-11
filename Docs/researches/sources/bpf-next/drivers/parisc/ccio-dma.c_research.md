# Research: sources/bpf-next/drivers/parisc/ccio-dma.c

Source group: `group-002942-83378366cc42`
Grouped report: `Docs/researches/groups/group-002942-83378366cc42_research.md`

## `sources/bpf-next/drivers/parisc/ccio-dma.c`
- Purpose: CCIO/U2/Uturn IOMMU and DMA implementation for first-generation cache-coherent PA-RISC systems.
- Important symbols/config: `struct ioc` owns MMIO registers, I/O page directory, allocation bitmap, locks, stats, and MMIO windows; `ccio_alloc_range()`/`ccio_free_range()` manage IOVA bitmap space; `ccio_io_pdir_entry()` encodes hardware PDIR entries; `ccio_map_single`, `ccio_map_sg`, `ccio_unmap_*`, `ccio_alloc/free` implement `dma_map_ops`; `ccio_ioc_init()` sizes and initializes the IOMMU.
- Dependencies: PARISC-specific cache/TLB instructions, `iommu-helpers.h`, resource APIs, PCI/parisc device infrastructure, optional `/proc` diagnostics, `iommu.h` helper hooks.
- Integration role: this is the low-level DMA backend selected by `CONFIG_IOMMU_CCIO`, and other PA-RISC drivers call into it indirectly via `hppa_dma_ops`, `ccio_request_resource()`, `ccio_allocate_resource()`, and `ccio_get_iommu()`.
- Risks: failure paths often `panic()` on resource exhaustion or oversized mappings; bitmap allocation policy is architecture-tuned and nontrivial; concurrency is lock-based but global hardware assumptions are strong; register encoding uses inline asm and platform coherency details that are easy to break.
- Study notes: read in layers: resource bitmap allocator, PDIR encoding/TLB invalidation, dma_ops, then IOC probe/init. `iommu-helpers.h` holds much of SG coalescing logic used here.
