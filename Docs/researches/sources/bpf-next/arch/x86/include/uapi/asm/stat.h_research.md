# Research: sources/bpf-next/arch/x86/include/uapi/asm/stat.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/stat.h`
Purpose: x86 `stat` ABI definitions across i386, x86-64, and legacy compat forms. Important symbols: `struct stat`, `struct stat64` on i386, `struct __old_kernel_stat`, `INIT_STRUCT_STAT_PADDING`. Dependencies/integration: userspace filesystem ABI and compat syscall translation. Risks/study notes: padding is explicit and must be initialized; i386 has broken-ino legacy baggage called out via `STAT64_HAS_BROKEN_ST_INO`.
