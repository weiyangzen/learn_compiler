# Research: sources/bpf-next/arch/x86/power/hibernate_64.c

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/power/hibernate_64.c`
Creates temporary 64-bit mappings for both the final kernel-text jump and the direct map across all `pfn_mapped[]` ranges, then relocates restore code and calls `restore_image()`. Dependencies are 4- vs 5-level paging helpers, `kernel_ident_mapping_init()`, and resume-safe page allocation. Risk is entirely page-table correctness; failures are fatal once image restore starts.
