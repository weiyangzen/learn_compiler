# Research: sources/bpf-next/arch/nios2/include/asm/pgtable.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/include/asm/pgtable.h`
Purpose: main Nios II page-table API and protection definitions. Important symbols include `VMALLOC_*`, `MODULES_*`, `MKP`, `PAGE_KERNEL/PAGE_SHARED/PAGE_COPY`, `PTRS_PER_*`, `PGDIR_*`, PTE state mutators, swap encoding helpers, `set_ptes()`, and `ptep_set_access_flags()`; it depends on `page.h`, cache/TLB flush APIs, and generic nopmd support. Integration role: ties Linux VM abstractions to Nios II TLBACC layout; risks: `set_ptes()` increments raw `pte_val` by `1`, so PFN layout assumptions are critical, and `pte_none()` relies on low-bit encoding details.
