# Research: sources/bpf-next/arch/powerpc/include/uapi/asm/stat.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/uapi/asm/stat.h`
Purpose: PowerPC `stat`/`stat64` ABI definitions, including legacy `__old_kernel_stat` on 32-bit and nanosecond timestamp support. Dependencies/integration: user ABI differing between PPC32 and PPC64 for `st_nlink` placement and time field widths; risk/study note: comments note compatibility with old glibc struct layout on 32-bit.
