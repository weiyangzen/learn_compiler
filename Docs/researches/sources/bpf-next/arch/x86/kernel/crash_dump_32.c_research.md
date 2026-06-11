# Research: sources/bpf-next/arch/x86/kernel/crash_dump_32.c

Source group: `group-000928-e4c6973b5936`
Grouped report: `Docs/researches/groups/group-000928-e4c6973b5936_research.md`

## `sources/bpf-next/arch/x86/kernel/crash_dump_32.c`
Provides 32-bit old-memory page copying for kdump kernels. The important pieces are `is_crashed_pfn_valid()` guarding non-PAE truncation hazards and `copy_oldmem_page()` using `kmap_local_pfn()` plus `copy_to_iter()`. Dependencies are highmem mapping, `pfn_pte()`/`pte_pfn()` behavior, and the generic crash dump iterator interface. Integration role is safe access to the previous kernel’s physical pages from a 32-bit dump kernel; main risk is non-PAE address truncation causing aliasing into wrong low memory. Study note: the validation is architecture-specific and exists solely because page-table encoding width differs across kdump scenarios.
