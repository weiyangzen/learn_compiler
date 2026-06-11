# Research: sources/bpf-next/include/linux/hmm-dma.h

Source group: `group-003761-805f7e474c15`
Grouped report: `Docs/researches/groups/group-003761-805f7e474c15_research.md`

## `sources/bpf-next/include/linux/hmm-dma.h`
- Purpose: helper API for mapping arrays of HMM PFNs into DMA addresses.
- Important symbols: `struct hmm_dma_map` with IOVA state, PFN list, DMA list, and entry size; allocation/free routines; per-index map/unmap helpers.
- Dependencies/integration: depends on DMA mapping and forward declarations for DMA IOVA and P2P DMA map state; intended as a bridge from HMM page discovery to DMA-ready address lists.
- Risks: entry sizing is caller-provided, so allocation and index arithmetic must stay consistent with whatever higher-level structure consumes `dma_list`. P2P DMA mapping adds topology-dependent failure modes.
- Study notes: this is a narrow utility layer; pair it conceptually with `hmm.h` page-state discovery.
