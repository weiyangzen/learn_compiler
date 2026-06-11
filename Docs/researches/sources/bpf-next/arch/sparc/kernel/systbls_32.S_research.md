# Research: sources/bpf-next/arch/sparc/kernel/systbls_32.S

Source group: `group-000892-c894720ca38c`
Grouped report: `Docs/researches/groups/group-000892-c894720ca38c_research.md`

## `sources/bpf-next/arch/sparc/kernel/systbls_32.S`
- Purpose: materializes the native 32-bit syscall table from generated header data.
- Important symbols: `sys_call_table`, inclusion of `<asm/syscall_table_32.h>`, `__SYSCALL` macro expansion to `.long`.
- Dependencies: generated `syscall_table_32.h` from the syscall build rules.
- Integration/risk/study: simple but ABI-critical; the macro intentionally ignores compat variants because this file is already the native 32-bit table.
