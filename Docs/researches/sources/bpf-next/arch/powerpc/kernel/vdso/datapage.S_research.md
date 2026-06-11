# Research: sources/bpf-next/arch/powerpc/kernel/vdso/datapage.S

Source group: `group-000826-3b58d526b068`
Grouped report: `Docs/researches/groups/group-000826-3b58d526b068_research.md`

## `sources/bpf-next/arch/powerpc/kernel/vdso/datapage.S`
- Purpose: vDSO accessors for syscall availability bitmap and timebase frequency.
- Important symbols/config: `__kernel_get_syscall_map()` returns either `CFG_SYSCALL_MAP32` or `CFG_SYSCALL_MAP64` and optionally writes `NR_syscalls`; `__kernel_get_tbfreq()` returns `CFG_TB_TICKS_PER_SEC`.
- Integration/risk/study notes: depends on datastore layout macros from `vdso_datapage.h` and symbol offsets generated from the final blob. This is simple ABI glue and a good entry point for understanding the vDSO datapage contract.
