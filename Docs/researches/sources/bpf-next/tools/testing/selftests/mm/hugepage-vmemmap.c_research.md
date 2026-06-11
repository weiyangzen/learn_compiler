# Research: sources/bpf-next/tools/testing/selftests/mm/hugepage-vmemmap.c

Source group: `group-004634-e29cf9a6867a`
Grouped report: `Docs/researches/groups/group-004634-e29cf9a6867a_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/hugepage-vmemmap.c`
- Purpose: verify hugetlb vmemmap optimization/page-flag layout by inspecting pagemap PFN and `/proc/kpageflags`.
- Important symbols/config: flag expectations `HEAD_PAGE_FLAGS` and `TAIL_PAGE_FLAGS`; `virt_to_pfn()` reads `/proc/self/pagemap`; `check_page_flags()` verifies first PFN is compound head+huge and the rest are compound tail+huge, explicitly checking fake `page_head` handling when `hugetlb_free_vmemmap` is enabled.
- Dependencies: `vm_util.h`, `/proc/self/pagemap`, `/proc/kpageflags`, hugetlb allocation.
- Integration role: ABI-adjacent validation that kernel page metadata for huge pages is exported consistently to user space.
- Risks: requires privileged PFN visibility on some kernels; direct `read()`/`lseek()` calls have minimal error handling.
- Study notes: this file is primarily about metadata correctness, not functional data access.
