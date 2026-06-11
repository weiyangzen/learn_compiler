# Research: sources/bpf-next/drivers/parisc/iommu-helpers.h

Source group: `group-002942-83378366cc42`
Grouped report: `Docs/researches/groups/group-002942-83378366cc42_research.md`

## `sources/bpf-next/drivers/parisc/iommu-helpers.h`
- Purpose: inline helpers shared by IOMMU implementations for SG coalescing and page-directory filling.
- Important symbols/config: `iommu_fill_pdir()` walks coalesced SG streams and calls a backend-supplied page-directory writer; `iommu_coalesce_chunks()` groups virtually contiguous SG entries subject to segment-size and boundary limits, then allocates IOVA ranges via a backend callback.
- Dependencies: assumes `struct ioc`, `space_t`, `IOVP_*`, `PIDE_FLAG`, `DBG_RUN_SG`, and SG/DMA helpers are defined by the including IOMMU implementation (`ccio-dma.c` here).
- Integration role: abstracts the common SG fast path away from CCIO/SBA-style backends while leaving low-level encoding/allocation policy pluggable.
- Risks: very macro-/context-dependent; correctness depends on caller-provided constants and on the encoded use of `sg_dma_address`/`sg_dma_len` as temporary metadata during coalescing.
- Study notes: read with the including file open; this header is not standalone.
