# Research: sources/bpf-next/drivers/iommu/iommufd/pages.c

Source group: `group-002053-50bc7118f210`
Grouped report: `Docs/researches/groups/group-002053-50bc7118f210_research.md`

## `sources/bpf-next/drivers/iommu/iommufd/pages.c`
- Purpose: implements `iopt_pages`, the PFN storage/movement layer that feeds IOAS areas, domains, and in-kernel access users. This is the most complex data-path code in the subset.
- Important symbols: `struct pfn_batch` compresses contiguous PFNs for efficient transfer; `struct pfn_reader` and helpers (`pfn_reader_first/next/destroy`) read PFNs from xarray, domains, user memory, memfd-backed folios, or dma-buf state; `iopt_alloc_*_pages()` build `iopt_pages`; `iopt_area_fill_domains()`/`iopt_area_unfill_domains()` synchronize domains; `iopt_area_add_access()`/`iopt_area_remove_access()` manage pinned in-kernel access windows; `iopt_pages_rw_access()` performs data copy through the PFN layer.
- Storage model: PFNs can live in `pages->pinned_pfns` xarray, in mapped IOMMU domains, or only at the original source (`uptr`, file, or dma-buf). Interval trees `access_itree` and `domains_itree` decide which storage tier currently holds each PFN index.
- Dependencies: deep use of page pinning APIs, folio helpers, DMA-BUF attach/pin/invalidate hooks, IOMMU map/unmap/iova-to-phys ops, and internal area/page helpers from `io_pagetable.h` and `double_span.h`.
- Integration role: lower layers in `ioas.c` and domain-management code rely on this file to make page pinning/unpinning, accounting, domain population, and access pinning behave correctly and failure-safely.
- Accounting and ownership: `iopt_pages_update_pinned()` supports `NONE`, `USER`, and `MM` accounting modes; `source_mm`, `source_task`, and `source_user` are carried with each `iopt_pages`; `update_unpinned()` and many destroy/unmap paths assume `npinned` and `last_npinned` invariants are maintained exactly.
- DMA-BUF path: `iopt_alloc_dmabuf_pages()` creates a lock-class-separated `pages->mutex`, disables pinned-page accounting, dynamically attaches to the dma-buf, and tracks every mapped domain so revoke notifications can unmap all affected IOVAs.
- Risks: this file is full of invariants around pin counts, contiguous PFN batching, unmap-before-unpin ordering, and partial-failure rollback. The security comment in `__iopt_area_unfill_domain()` is particularly important: PFNs must never be unpinned while still DMA mapped.
- Study notes: read in layers. First the comments at the top, then `pfn_batch`, then `pfn_reader`, then domain fill/unfill paths, then access APIs. The file is designed around destroy paths never failing, which explains many seemingly redundant storage copies.
