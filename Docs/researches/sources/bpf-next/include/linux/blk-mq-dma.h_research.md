# Research: sources/bpf-next/include/linux/blk-mq-dma.h

Source group: `group-003745-110178ceac2f`
Grouped report: `Docs/researches/groups/group-003745-110178ceac2f_research.md`

## `sources/bpf-next/include/linux/blk-mq-dma.h`
Purpose: iterator-based DMA mapping interface for blk-mq requests, including peer-to-peer DMA and IOVA-coalesced mappings.

Important symbols/configuration: `blk_map_iter` tracks current bio/bvec position; `blk_dma_iter` carries output DMA address/length, P2P mapping state, status, and internal iterator. Exported iteration entry points are `blk_rq_dma_map_iter_start()` and `_next()`. Inline helpers: `blk_rq_dma_map_coalesce()` detects full coalescing via `dma_use_iova()`, and `blk_rq_dma_unmap()` encapsulates the different teardown rules for bus addresses, IOVA-backed mappings, MMIO/P2P, and devices that do not require unmap.

Dependencies: `blk-mq.h`, `pci-p2pdma.h`, DMA IOVA APIs via transitive headers.

Integration role: low-level bridge between blk-mq request layout and bus/DMA address generation for drivers that want iterative mapping rather than prebuilt SG lists.

Risks: unmap semantics vary materially by `pci_p2pdma_map_type` and `dma_use_iova()`. Callers that manually unmap without checking `blk_rq_dma_unmap()` can double-unmap or leak mappings.

Study notes: this file is small but important when reading modern drivers that bypass classic `blk_rq_map_sg()` paths.
