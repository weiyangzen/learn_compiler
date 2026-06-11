# Research: sources/bpf-next/arch/x86/kernel/cpu/sgx/main.c

Source group: `group-000927-3e6c7456e045`
Grouped report: `Docs/researches/groups/group-000927-3e6c7456e045_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/sgx/main.c`
- Purpose: global SGX subsystem init plus EPC section discovery, page allocator, page reclaimer thread, poison handling, provision device, and `EUPDATESVN` usage counting.
- Important symbols: `sgx_epc_sections[]`, `ksgxd`, `sgx_reclaim_pages()`, `sgx_alloc_epc_page()`, `sgx_free_epc_page()`, `arch_memory_failure()`, `sgx_page_cache_init()`, `sgx_update_svn()`, `sgx_inc_usage_count()`, `sgx_init()`.
- Dependencies/integration: shared by native SGX and KVM vEPC paths; uses ENCLS helpers, NUMA-aware free lists, shmem-backed reclamation, and sysfs visibility updates for SGX-capable nodes.
- Risks/study notes: reclaim path coordinates TLB shootdown, `EBLOCK`, `EWB`, VA-slot allocation, and optional SECS eviction; poison handling is conservative and not fully proactive for async errors; first-user `EUPDATESVN` can fail with `-EAGAIN` if DRNG entropy is insufficient.
