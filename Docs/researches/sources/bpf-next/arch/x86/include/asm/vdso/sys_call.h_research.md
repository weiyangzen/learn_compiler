# Research: sources/bpf-next/arch/x86/include/asm/vdso/sys_call.h

Source group: `group-000919-b1028af220c3`
Grouped report: `Docs/researches/groups/group-000919-b1028af220c3_research.md`

## `sources/bpf-next/arch/x86/include/asm/vdso/sys_call.h`
Purpose: macro layer for issuing inline syscalls from x86 vDSO code on both 64-bit and 32-bit. Important symbols: architecture selectors `__sys_instr`, `__sys_nr`, register-name macros, `_VDSO_SYSCALL`, and `VDSO_SYSCALL0` through `VDSO_SYSCALL5`. Dependencies: `linux/compiler.h`, `asm/cpufeatures.h`, `asm/alternative.h`; 32-bit uses `ALTERNATIVE(..., "call __kernel_vsyscall", X86_FEATURE_SYSFAST32)`. Integration role: shared plumbing used by x86 vDSO helpers such as time fallbacks to invoke real syscalls without libc. Risks: inline-asm register pinning is ABI-critical; 32-bit intentionally stops at 5 args because a 6-arg form would need special `%ebp` handling with frame pointers.
