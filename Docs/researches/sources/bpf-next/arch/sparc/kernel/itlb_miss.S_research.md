# Research: sources/bpf-next/arch/sparc/kernel/itlb_miss.S

Source group: `group-000888-b06865d45377`
Grouped report: `Docs/researches/groups/group-000888-b06865d45377_research.md`

## `sources/bpf-next/arch/sparc/kernel/itlb_miss.S`
Purpose: fast-path instruction TLB miss handler fragment. Important symbols: `ASI_IMMU_TSB_8KB_PTR`, `ASI_IMMU`, `ASI_ITLB_DATA_IN`, `FAULT_CODE_ITLB`, `_PAGE_EXEC_4U`, `kvmap_itlb`, `tsb_miss_itlb`, `tsb_do_fault`. Dependencies: IMMU ASIs, TSB macros/layout, external miss/fault labels. Integration role: mirrors the DTLB miss fast path but adds an executable-permission check before loading the ITLB. Risks/study notes: the permission test on `%g5` is central; any change in PTE encoding or branch reach would break this trap-table snippet.
