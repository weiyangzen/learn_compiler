# Research: sources/bpf-next/arch/x86/kernel/cpu/sgx/sgx.h

Source group: `group-000927-3e6c7456e045`
Grouped report: `Docs/researches/groups/group-000927-3e6c7456e045_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/sgx/sgx.h`
- Purpose: common SGX backend definitions and allocator API.
- Important symbols: `sgx_epc_page`, `sgx_numa_node`, `sgx_epc_section`, page flags `SGX_EPC_PAGE_RECLAIMER_TRACKED` / `SGX_EPC_PAGE_IS_FREE`, helpers `sgx_get_epc_phys_addr()` / `virt_addr()`, exported allocator/reclaimer/update functions.
- Dependencies/integration: shared across native SGX, KVM vEPC, and common EPC management.
- Risks/study notes: the header exposes the ownership model for EPC pages; `sgx_get_epc_*()` relies on array-index arithmetic over `section->pages`, so section metadata integrity matters.
