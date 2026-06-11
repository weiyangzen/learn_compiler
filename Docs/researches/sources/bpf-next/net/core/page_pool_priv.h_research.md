# Research: sources/bpf-next/net/core/page_pool_priv.h

Source group: `group-004050-cf5c8ec07820`
Grouped report: `Docs/researches/groups/group-004050-cf5c8ec07820_research.md`

## `sources/bpf-next/net/core/page_pool_priv.h`
- Purpose: private declarations/helpers shared inside page-pool implementation files.
- Important symbols: exported `page_pools_lock`, list/unlist APIs, `page_pool_inflight()`, `page_pool_set_dma_addr_netmem()` compression helper for 32-bit arches with 64-bit DMA, and conditional declarations/stubs for `page_pool_set_pp_info()`, `page_pool_clear_pp_info()`, `page_pool_check_memory_provider()`.
- Dependencies/config: `CONFIG_PAGE_POOL` gates real implementations; includes `netmem_priv.h`.
- Integration role: small bridge between allocator core and user/netdev integration code.
- Risks: DMA-address compression assumes page alignment; callers must honor config stubs when page-pool support is disabled.
- Study notes: useful as the interface summary for `page_pool.c` and `page_pool_user.c`.
