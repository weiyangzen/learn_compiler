# Research: sources/bpf-next/arch/um/include/asm/syscall-generic.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/asm/syscall-generic.h`
- Purpose: architecture-specific syscall argument/result accessors.
- Important symbols: `syscall_get_nr()`, `syscall_set_nr()`, `syscall_get_error()`, `syscall_get_arguments()`, `syscall_set_arguments()`, `syscall_set_return_value()`.
- Dependencies/integration: generic syscall tracing/audit/seccomp paths use these hooks.
- Risks/study notes: argument access is pure register extraction from `uml_pt_regs`.
