# Research: sources/bpf-next/arch/powerpc/mm/book3s64/iommu_api.c

Source group: `group-000835-bf73ab2f7aa5`
Grouped report: `Docs/researches/groups/group-000835-bf73ab2f7aa5_research.md`

## `sources/bpf-next/arch/powerpc/mm/book3s64/iommu_api.c`
Implements per-`mm_struct` preregistered memory tracking for SPAPR TCE/IOMMU use. `mm_iommu_do_alloc()` pins user pages or records device memory, computes the largest safe `pageshift`, rejects overlapping regions, and stores physical addresses in `mm->context.iommu_group_mem_list`; paired lookup/get/put/release helpers use RCU plus `mem_list_mutex`, and translation helpers like `mm_iommu_ua_to_hpa()` expose HPA lookup. Dependencies include GUP (`pin_user_pages`), locked-VM accounting, hugepage detection, and MM context lifetime; key risks are long-term pinning/resource leaks and the split lifetime rules between `used` and `mapped` reference counters.
