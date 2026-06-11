# Research: sources/bpf-next/arch/sparc/include/uapi/asm/posix_types.h

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/include/uapi/asm/posix_types.h`
Purpose: arch-specific base typedefs used by generic POSIX types. Important symbols: 64-bit `__kernel_long_t`/`__kernel_old_timeval` path and 32-bit `__kernel_size_t`, uid/gid/mode/dev types. Integration/risk/study: compile-time width changes here drive many other UAPI struct layouts.
