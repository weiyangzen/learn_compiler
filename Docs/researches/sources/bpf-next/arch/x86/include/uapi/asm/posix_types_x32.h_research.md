# Research: sources/bpf-next/arch/x86/include/uapi/asm/posix_types_x32.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/posix_types_x32.h`
Purpose: x32-specific long-sized type overrides layered on top of 64-bit definitions. Important symbols: `__kernel_long_t`, `__kernel_ulong_t`. Dependencies/integration: used to express ILP32 userspace atop x86-64 kernel ABI conventions. Risks/study notes: x32’s mixed model is easy to mishandle if code assumes “64-bit kernel == 64-bit long”.
