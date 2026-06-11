# Research: sources/bpf-next/drivers/dma-buf/udmabuf.c

Source group: `group-001258-ba6b3f03d112`
Grouped report: `Docs/researches/groups/group-001258-ba6b3f03d112_research.md`

## `sources/bpf-next/drivers/dma-buf/udmabuf.c`
- Purpose: exports sealed memfd-backed pages as a `dma_buf` through misc device `udmabuf`; key paths are `udmabuf_create()`, `udmabuf_pin_folios()`, `export_udmabuf()`, DMA-buf ops for `mmap/vmap/map_dma_buf`, and ioctls `UDMABUF_CREATE`/`UDMABUF_CREATE_LIST`.
- Dependencies/integration: depends on memfd/shmem/hugetlb validation, folio pinning, scatter-gather mapping, DMA-buf reservation rules, and module params `list_limit` and `size_limit_mb`; it is a bridge from userspace memfd ranges to importable DMA memory. Risks/study notes: only shared mappings are allowed, page alignment and seals are mandatory, CPU access caches a mapped `sg_table`, and the visible code is sensitive to folio pin/unpin correctness and large-range resource pressure.
