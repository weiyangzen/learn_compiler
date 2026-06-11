# Research: sources/bpf-next/arch/x86/kernel/audit_64.c

Source group: `group-000923-a33962e94028`
Grouped report: `Docs/researches/groups/group-000923-a33962e94028_research.md`

## `sources/bpf-next/arch/x86/kernel/audit_64.c`
- Purpose: x86-64 syscall/audit classification glue, including native and optional IA32 emulation class registration.
- Important symbols/configuration: `dir_class`, `read_class`, `write_class`, `chattr_class`, `signal_class`, `audit_classify_arch()`, `audit_classify_syscall()`, `audit_classes_init()`, `__initcall(audit_classes_init)`.
- Dependencies: asm-generic audit class include files, `audit_register_class()`, syscall numbers from `asm/unistd.h`, and optional `ia32_*` helpers under `CONFIG_IA32_EMULATION`.
- Integration role: maps syscall numbers to audit semantic classes (`OPEN`, `OPENAT`, `EXECVE`, etc.) and registers bitmap-style class tables consumed by the generic audit subsystem.
- Risks: classification drift if syscall tables evolve; native handling only special-cases a small set of syscalls and treats the rest as `AUDITSC_NATIVE`.
- Study notes: the compile-time included class arrays are the main payload; runtime code is thin dispatch/registration.
