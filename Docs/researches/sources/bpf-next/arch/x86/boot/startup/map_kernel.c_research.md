# Research: sources/bpf-next/arch/x86/boot/startup/map_kernel.c

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/boot/startup/map_kernel.c`
Builds and fixes up early top-level page tables for the 64-bit kernel transition, handling 4-level vs 5-level paging, identity maps for switchover, SME encryption mask adjustments, and invalidation of speculative mappings outside the loaded kernel image. It depends on prebuilt page-table arrays, SEV/SME helpers, and load-time relocation math; this file is central to how the boot loader’s physical placement becomes the kernel’s initial virtual mapping.
