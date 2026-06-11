# Research: sources/bpf-next/net/core/netmem_priv.h

Source group: `group-004050-cf5c8ec07820`
Grouped report: `Docs/researches/groups/group-004050-cf5c8ec07820_research.md`

## `sources/bpf-next/net/core/netmem_priv.h`
- Purpose: low-level private helpers for `netmem_ref` metadata used by page-pool and net_iov-backed netmem.
- Important symbols: `netmem_get_pp_magic()`, `netmem_is_pp()`, `netmem_set_pp()`, `netmem_set_dma_addr()`, `netmem_get_dma_index()`, `netmem_set_dma_index()`.
- Dependencies/config: relies on `netmem_to_nmdesc()`, `NET_IOV`, `PP_DMA_INDEX_MASK/SHIFT`, and `PageNetpp`.
- Integration role: encapsulates storage of page-pool pointer, DMA address, and DMA index inside the shared netmem descriptor/page layout.
- Risks: comments explicitly note a fragile assumption that `struct page` and `net_iov` share the `page_type` offset; misuse on `net_iov` paths triggers `WARN_ON_ONCE`.
- Study notes: read this before `page_pool_priv.h` and `page_pool.c` to understand how metadata is encoded.
