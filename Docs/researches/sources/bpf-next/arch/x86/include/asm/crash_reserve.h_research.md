# Research: sources/bpf-next/arch/x86/include/asm/crash_reserve.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/crash_reserve.h`
- Purpose: crashkernel reservation limits and defaults for x86.
- Important symbols: `CRASH_ALIGN`, `CRASH_ADDR_LOW_MAX`, `CRASH_ADDR_HIGH_MAX`, `DEFAULT_CRASH_KERNEL_LOW_SIZE`, `crash_low_size_default()`, `HAVE_ARCH_ADD_CRASH_RES_TO_IOMEM_EARLY`.
- Dependencies/integration: depends on `swiotlb_size_or_default()` and paging-mode constraints.
- Risks/study notes: 64-bit high limit is capped at 64 TB to support jumps from 5-level to 4-level paging; low-memory default reserves extra space for SWIOTLB.
