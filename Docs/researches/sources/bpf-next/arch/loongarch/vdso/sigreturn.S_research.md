# Research: sources/bpf-next/arch/loongarch/vdso/sigreturn.S

Source group: `group-000752-940ba435c1c4`
Grouped report: `Docs/researches/groups/group-000752-940ba435c1c4_research.md`

## `sources/bpf-next/arch/loongarch/vdso/sigreturn.S`
- Purpose: minimal LoongArch vDSO signal-return trampoline.
- Important symbols/config: `__vdso_rt_sigreturn` is emitted via `SYM_SIGFUNC_START/END`; it loads `a7` with `__NR_rt_sigreturn` and executes `syscall 0`.
- Dependencies: `asm/vdso/vdso.h` for vDSO symbol macros, `uapi/asm/unistd.h` for the syscall number, and LoongArch asm/reg headers for ABI register names and helpers.
- Integration role: provides the kernel-visible vDSO entry used when returning from realtime signal handlers; the linker script later aliases it as `VDSO_sigreturn`.
- Risks/study notes: deliberately no prologue/epilogue or error path; correctness is entirely tied to LoongArch syscall ABI and the exported symbol name.
