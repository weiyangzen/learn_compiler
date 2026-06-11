# Research: sources/bpf-next/arch/x86/include/uapi/asm/auxvec.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/auxvec.h`
Purpose: x86-specific ELF auxiliary vector constants. Important symbols: `AT_SYSINFO`, `AT_SYSINFO_EHDR`, `AT_VECTOR_SIZE_ARCH`. Dependencies/integration: used by exec/vDSO/userspace ABI code; `AT_VECTOR_SIZE_ARCH` is config-sensitive for compat vs native x86-64. Risks/study notes: tiny but ABI-visible; wrong count or IDs would mis-size auxvec handling.
