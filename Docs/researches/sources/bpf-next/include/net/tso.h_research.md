# Research: sources/bpf-next/include/net/tso.h

Source group: `group-003841-c7f766a5d2b3`
Grouped report: `Docs/researches/groups/group-003841-c7f766a5d2b3_research.md`

## `sources/bpf-next/include/net/tso.h`

- Purpose: generic TCP segmentation offload helpers plus newer DMA mapping helpers for GSO payloads.
- Important symbols/configuration: `struct tso_t` for header/data iteration, `TSO_HEADER_SIZE`, `tso_count_descs()`, builder/start prototypes; `struct tso_dma_map` and `struct tso_dma_map_completion_state` encapsulate IOVA-path vs fallback per-region mapping.
- Dependencies: `sk_buff`, DMA mapping/IOMMU APIs, frag metadata, IP header details.
- Integration role: used by drivers to walk GSO packets, build segment headers, and map/unmap payload DMA with a common abstraction that can exploit contiguous IOVA mappings.
- Risks/study notes: completion-time cleanup is split between generic `tso_dma_map_complete()` and driver fallback unmapping; callers must preserve `completion_state` accurately or leak mappings; the IOVA fast path is conditional and invisible unless the driver checks the boolean return.
