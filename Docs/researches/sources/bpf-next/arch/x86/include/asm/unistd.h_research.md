# Research: sources/bpf-next/arch/x86/include/asm/unistd.h

Source group: `group-000918-7af2c9107a6f`
Grouped report: `Docs/researches/groups/group-000918-7af2c9107a6f_research.md`

## `sources/bpf-next/arch/x86/include/asm/unistd.h`
Purpose: x86 syscall-number and legacy syscall-capability aggregation header.

Important symbols/configuration: selects 32-bit vs 64-bit/x32/ia32 syscall tables with `CONFIG_X86_32`. Exposes `NR_syscalls`, `IA32_NR_syscalls`, and `X32_NR_syscalls` where relevant. A large set of `__ARCH_WANT_*` macros advertises legacy syscall support expectations to generic syscall code.

Dependencies/integration: depends on UAPI syscall number headers plus arch-specific generated syscall lists. It is build/configuration glue rather than runtime logic.

Risks/study notes: these macros affect syscall table composition and compat handling, so changes are ABI-sensitive. The 64-bit branch still includes compat IA32 and x32 syscall spaces, which is important when studying mixed-ABI support.
