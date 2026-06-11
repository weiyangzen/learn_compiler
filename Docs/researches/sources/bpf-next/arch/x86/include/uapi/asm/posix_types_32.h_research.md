# Research: sources/bpf-next/arch/x86/include/uapi/asm/posix_types_32.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/posix_types_32.h`
Purpose: 32-bit x86 overrides for legacy kernel scalar types before including generic POSIX types. Important symbols: `__kernel_mode_t`, `__kernel_ipc_pid_t`, `__kernel_uid_t`, `__kernel_old_dev_t`. Dependencies/integration: feeds 32-bit userspace structure layouts. Risks/study notes: namespace macro redefinitions are deliberate UAPI patterning.
