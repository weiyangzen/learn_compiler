# Research: sources/bpf-next/drivers/staging/media/ipu7/ipu7-dma.c

Source group: `group-003337-3e1148639615`
Grouped report: `Docs/researches/groups/group-003337-3e1148639615_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-dma.c`
- Purpose: custom DMA/IOVA allocator and scatterlist mapper for IPU7, layered over PCI DMA and the IPU7 MMU.
- Important symbols: `struct vm_info`, `ipu7_dma_alloc/free/mmap`, `ipu7_dma_map_sg/unmap_sg`, `ipu7_dma_sync_*`, internal page-allocation helpers.
- Dependencies: DMA mapping, IOVA, VM/page APIs, `ipu7-bus.h`, `ipu7-mmu.h`.
- Integration role: gives subsystem drivers CPU-visible memory with IPU-visible IOVA addresses and provides MMU-backed SG remapping.
- Risks: `ipu7_dma_map_sg()` returns `0` when `alloc_iova()` fails instead of a negative errno; SG mapping rejects nonzero `sg->offset`; cache maintenance is explicit via `clflush_cache_range()`, so coherence assumptions are architecture-sensitive.
- Study notes: this is not standard `dma_alloc_coherent`; it is “allocate pages, map to PCI DMA, then map those into the device MMU”.
