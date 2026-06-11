# Research: sources/bpf-next/arch/parisc/kernel/vdso64/vdso64_generic.c

Source group: `group-000806-f1c836cc48e1`
Grouped report: `Docs/researches/groups/group-000806-f1c836cc48e1_research.md`

## `sources/bpf-next/arch/parisc/kernel/vdso64/vdso64_generic.c`
- Purpose: fallback vDSO implementations for `gettimeofday` and `clock_gettime`; both immediately issue real syscalls instead of reading kernel-provided shared time state.
- Important symbols/deps: `__vdso_gettimeofday`, `__vdso_clock_gettime`, `__NR_gettimeofday`, `__NR_clock_gettime`, and `syscall2(...)` from the PA-RISC syscall ABI headers. Risk/study notes: this is ABI glue, not a performance vDSO; any benefit is mostly symbol availability/compatibility rather than syscall avoidance.
