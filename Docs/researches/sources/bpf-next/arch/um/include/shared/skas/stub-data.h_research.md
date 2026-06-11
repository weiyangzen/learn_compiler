# Research: sources/bpf-next/arch/um/include/shared/skas/stub-data.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/shared/skas/stub-data.h`
- Purpose: defines the in-memory ABI of the UML syscall/signal stub pages.
- Important symbols: `struct stub_init_data`, `struct stub_syscall`, `struct stub_data`, `STUB_NEXT_SYSCALL`, `enum stub_syscall_type`.
- Dependencies/integration: used by syscall-stub setup, seccomp mode, and shared signal-handling state between host processes.
- Risks/study notes: layout is tightly space-constrained to one page and includes fixed offsets/state shared with signal handlers, so it is ABI-sensitive.
