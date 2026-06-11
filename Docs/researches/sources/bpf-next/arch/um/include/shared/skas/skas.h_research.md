# Research: sources/bpf-next/arch/um/include/shared/skas/skas.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/shared/skas/skas.h`
- Purpose: shared SKAS-mode declarations.
- Important symbols: `using_seccomp`, `new_thread_handler()`, `handle_syscall()`, `current_stub_stack()`, `current_mm_id()`, `current_mm_sync()`, jmpbuf locks.
- Dependencies/integration: process/memory/trap code in SKAS mode.
- Risks/study notes: much of UML’s real execution model hangs off these hooks.
