# Research: sources/bpf-next/arch/sparc/kernel/systbls_64.S

Source group: `group-000892-c894720ca38c`
Grouped report: `Docs/researches/groups/group-000892-c894720ca38c_research.md`

## `sources/bpf-next/arch/sparc/kernel/systbls_64.S`
- Purpose: materializes sparc64 native syscall table and, when `CONFIG_COMPAT` is enabled, the compat 32-bit dispatch table.
- Important symbols: `sys_call_table32`, `sys_call_table64`, alias `sys_call_table`, inclusion of `<asm/syscall_table_{32,64}.h>`.
- Dependencies: generated headers and `CONFIG_COMPAT`.
- Integration/risk/study: `__SYSCALL_WITH_COMPAT` maps to compat entrypoints for `sys_call_table32` and native entrypoints for `sys_call_table64`; this is the assembly endpoint of the table-generation pipeline.
