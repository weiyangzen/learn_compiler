# Research: sources/bpf-next/arch/x86/um/sys_call_table_64.c

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/sys_call_table_64.c`
Purpose: builds the 64-bit UML syscall dispatch table. Important configuration: same pattern as 32-bit but only stubs hardware-only `iopl/ioperm`. Integration role: 64-bit guest syscall dispatch. Risks/study notes: table order is ABI.
