# Research: sources/bpf-next/arch/x86/include/uapi/asm/vsyscall.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/vsyscall.h`
Purpose: defines legacy vsyscall function indices and fixed mapping address. Important symbols: `enum vsyscall_num`, `VSYSCALL_ADDR`. Dependencies/integration: relates to legacy x86-64 userspace ABI and vDSO/vsyscall emulation. Risks/study notes: old but ABI-visible fixed-address contract.
