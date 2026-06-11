# Research: sources/bpf-next/include/net/page_pool/helpers.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/page_pool/helpers.h`
- Purpose: driver-facing inline convenience layer over page-pool allocation, fragmentation, DMA sync, and recycling.
- Important symbols: allocation wrappers (`page_pool_dev_alloc_pages`, `page_pool_dev_alloc_frag`, `page_pool_alloc_netmem`, `page_pool_dev_alloc_va`), ref/fragment helpers (`page_pool_fragment_page`, `page_pool_unref_page`, `page_pool_ref_page`), recycle/put helpers, DMA accessors, and unreadable-memory query.
- Dependencies: `page_pool/types.h`, `netmem`, DMA API, `CONFIG_PAGE_POOL_STATS`.
- Integration role: NIC/XDP drivers use this header on hot paths instead of touching `struct page_pool` internals directly.
- Risks/study notes: fragment accounting semantics are subtle; `dma_sync_size == -1` has special meaning; some helpers become no-ops or limited stubs depending on config; drivers using unreadable netmem must tolerate `netmem_address()==NULL`.
