# Research: sources/bpf-next/arch/powerpc/mm/copro_fault.c

Source group: `group-000836-17f78338ea06`
Grouped report: `Docs/researches/groups/group-000836-17f78338ea06_research.md`

## `sources/bpf-next/arch/powerpc/mm/copro_fault.c`
- Purpose: fault handling support for coprocessors/accelerators (SPU/AFU) accessing process memory, plus hash-mode SLB descriptor calculation for copro MMUs.
- Important symbols/config: `copro_handle_mm_fault()`, `copro_calculate_slb()`. The latter is only built for `CONFIG_PPC_64S_HASH_MMU`.
- Dependencies/integration: mirrors portions of normal page-fault flow using `lock_mm_and_find_vma()` and `handle_mm_fault()`. SLB calculation depends on slice/page-size and region-ID helpers.
- Risks: explicitly “not fully in sync” with core `do_page_fault`; corner cases may diverge. Radix/hash differences matter for PROTFAULT expectations.
- Study notes: useful as a compact reference for “foreign mm fault” handling without the full complexity of `fault.c`.
