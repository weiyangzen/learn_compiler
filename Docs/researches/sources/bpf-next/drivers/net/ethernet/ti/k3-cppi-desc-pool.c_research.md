# Research: sources/bpf-next/drivers/net/ethernet/ti/k3-cppi-desc-pool.c

Source group: `group-002669-a38e9c1c2673`
Grouped report: `Docs/researches/groups/group-002669-a38e9c1c2673_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/k3-cppi-desc-pool.c`
- Generic TI K3 CPPI5 descriptor-pool utility: creates a coherent DMA-backed descriptor arena, fronts it with `gen_pool`, and provides CPU/DMA address translation plus sideband `desc_info` storage.
- Important symbols: `struct k3_cppi_desc_pool`, `k3_cppi_desc_pool_create_name()`, `k3_cppi_desc_pool_alloc()/free()`, `k3_cppi_desc_pool_virt2dma()/dma2virt()`, and per-descriptor info accessors.
- Dependencies: `dma_alloc_coherent()`, `gen_pool`, kernel memory allocators, and the companion header.
- Integration role: reusable infrastructure for TI Ethernet/DMA drivers that need fixed-size descriptor allocation from a DMA-coherent pool.
- Risks/study notes: descriptor size is rounded up to a power of two, which callers must account for; `desc_info_set()` / `desc_info()` do no bounds checking; the allocator does not zero descriptors on allocation/free, so callers must initialize contents explicitly.
