# Research: sources/bpf-next/arch/x86/um/asm/syscall.h

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/asm/syscall.h`
Purpose: defines UML syscall table type and audit architecture reporting. Important symbols: `sys_call_ptr_t`, `sys_call_table[]`, `syscall_get_arch()`. Dependencies: generic syscall helpers and audit constants. Integration role: shared ABI for syscall table compilation and tracing. Risks/study notes: syscall function prototype is fully untyped as six `unsigned long` args, matching table generation style.
