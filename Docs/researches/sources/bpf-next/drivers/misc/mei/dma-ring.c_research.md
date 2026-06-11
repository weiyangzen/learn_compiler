# Research: sources/bpf-next/drivers/misc/mei/dma-ring.c

Source group: `group-002306-21150615134c`
Grouped report: `Docs/researches/groups/group-002306-21150615134c_research.md`

## `sources/bpf-next/drivers/misc/mei/dma-ring.c`
- Purpose: managed allocation and ring-buffer access for MEI host/device DMA ring descriptors.
- Important symbols/config: descriptor alloc/free helpers, `mei_dmam_ring_alloc/free`, `mei_dma_ring_is_allocated`, `mei_dma_ring_reset`, data movers `mei_dma_ring_read/write`, and `mei_dma_ring_empty_slots`.
- Dependencies: coherent DMA allocation, HBM DMA-ring control layout (`struct hbm_dma_ring_ctrl`), and descriptor slots defined in `mei_dev.h`.
- Integration role: used by MEI write/read paths for large or GSC-style transfers where payload lives in a shared DMA ring instead of inline host buffer space.
- Risks: descriptor sizes must be powers of two; slot arithmetic and wraparound are manual; there is no locking in this file, so callers must serialize accesses correctly.
- Study notes: indices are maintained in dwords/slots, while public APIs use byte lengths and convert with `mei_data2slots()` / shifts by 2.
