# Research: sources/bpf-next/arch/x86/um/sys_call_table_32.c

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/sys_call_table_32.c`
Purpose: builds the 32-bit UML syscall dispatch table from generic x86 syscall lists with UML-specific omissions. Important configuration: stubs out `sys_iopl`, `sys_ioperm`, `sys_vm86old`, `sys_vm86`, expands `asm/syscalls_32.h` twice, exports `syscall_table_size`. Integration role: guest system-call dispatch core. Risks/study notes: any syscall list mismatch with register ABI or compat expectations breaks guest ABI.
