# Research: sources/bpf-next/arch/x86/include/uapi/asm/posix_types_64.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/posix_types_64.h`
Purpose: x86-64 overrides for old uid/gid/dev types before generic POSIX types. Important symbols: `__kernel_old_uid_t`, `__kernel_old_gid_t`, `__kernel_old_dev_t`. Dependencies/integration: supports old ABI fields in structures like `stat`. Risks/study notes: only a few legacy types differ here.
