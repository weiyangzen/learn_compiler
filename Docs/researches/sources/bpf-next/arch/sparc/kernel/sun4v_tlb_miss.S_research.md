# Research: sources/bpf-next/arch/sparc/kernel/sun4v_tlb_miss.S

Source group: `group-000892-c894720ca38c`
Grouped report: `Docs/researches/groups/group-000892-c894720ca38c_research.md`

## `sources/bpf-next/arch/sparc/kernel/sun4v_tlb_miss.S`
- Purpose: sun4v trap handlers for TLB misses, TSB misses, protection faults, access exceptions, unaligned faults, privileged actions, and trap-table patching.
- Important symbols: `sun4v_itlb_miss`, `sun4v_dtlb_miss`, `sun4v_dtlb_prot`, `sun4v_*acc*`, `sun4v_mna`, `sun4v_patch_tlb_handlers`, and macros `LOAD_*TLB_INFO`, `COMPUTE_TSB_PTR`.
- Dependencies: scratchpad fault-info block, hypervisor MMU trap API (`HV_MMU_MAP_ADDR_TRAP`), shared page-table-walk helpers (`tsb_miss_page_table_walk*`), and many C fault-report handlers.
- Integration role: fast-paths TSB hits directly into hypervisor MMU mappings, falls back to common page-table walks/fault handling, and runtime-patches generic trap-table slots to these sun4v-specific implementations.
- Risks/study: scratchpad and register conventions are extremely dense; error paths persist failing vaddr/ctx/pte/error globals before switching to TL1 reporting, which is useful when tracing fatal MMU faults.
