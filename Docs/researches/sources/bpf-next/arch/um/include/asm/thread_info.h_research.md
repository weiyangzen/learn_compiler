# Research: sources/bpf-next/arch/um/include/asm/thread_info.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/asm/thread_info.h`
- Purpose: UML `thread_info` definition and TIF flag assignments.
- Important symbols: `struct thread_info`, `THREAD_SIZE`, `INIT_THREAD_INFO`, `TIF_*` and `_TIF_*` flag masks.
- Dependencies/integration: scheduler, syscall exit work, signal handling, and low-level task state.
- Risks/study notes: `_TIF_WORK_MASK` controls post-interrupt/post-syscall work loops such as `interrupt_end()`.
