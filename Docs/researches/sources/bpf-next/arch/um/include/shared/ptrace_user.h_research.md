# Research: sources/bpf-next/arch/um/include/shared/ptrace_user.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/shared/ptrace_user.h`
- Purpose: ptrace register access declarations for UML user-side code.
- Important symbols: `ptrace_getregs()`, `ptrace_setregs()`.
- Dependencies/integration: layered on top of host `sys/ptrace.h` and `sysdep/ptrace_user.h`.
- Risks/study notes: no implementation details here.
