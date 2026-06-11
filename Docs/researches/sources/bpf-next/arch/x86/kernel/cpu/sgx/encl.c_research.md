# Research: sources/bpf-next/arch/x86/kernel/cpu/sgx/encl.c

Source group: `group-000927-3e6c7456e045`
Grouped report: `Docs/researches/groups/group-000927-3e6c7456e045_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/sgx/encl.c`
- Purpose: core enclave memory-management implementation: EPC load/reload, backing-store interaction, VMA fault/access hooks, mm tracking, VA-slot handling, and enclave teardown.
- Important symbols: `__sgx_encl_eldu()`, `sgx_encl_load_secs()`, `sgx_encl_load_page*()`, `sgx_encl_eaug_page()`, `sgx_vma_fault()`, `sgx_encl_may_map()`, `sgx_encl_release()`, `sgx_encl_mm_add()`, `sgx_zap_enclave_ptes()`, `sgx_alloc_va_page()`, `sgx_encl_free_epc_page()`.
- Dependencies/integration: ties together shmem backing pages, ENCLS helpers, xarray page tracking, SRCU/mmu notifiers, and EPC reclaim support from `main.c`.
- Risks/study notes: lock ordering is intricate (`encl->lock`, xarray lock, mmap lock, SRCU); `desc` packs both address and reclaim/VA metadata; PCMD truncation has explicit race avoidance through `SGX_ENCL_PAGE_BEING_RECLAIMED`.
