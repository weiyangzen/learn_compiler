# Research: sources/bpf-next/arch/powerpc/include/asm/vdso/arch_data.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/vdso/arch_data.h`
Purpose: defines per-arch data copied into the vDSO datapage, including timebase frequency, cache block sizes, and syscall availability bitmaps. Dependencies/integration: layout differs for PPC64 vs PPC32 and uses `NR_syscalls` to size bitmaps; risk/study note: this is user-visible shared memory layout, so padding and field order are ABI-critical.
