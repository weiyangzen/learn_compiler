# Research: sources/bpf-next/include/asm-generic/syscall.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/syscall.h`
- Purpose: documents and declares the arch contract for tracing/manipulating in-flight syscalls.
- Key symbols: prototypes for `syscall_get_nr`, `syscall_set_nr`, `syscall_rollback`, `syscall_get_error`, `syscall_get_return_value`, `syscall_set_return_value`, `syscall_get_arguments`, `syscall_set_arguments`, `syscall_get_arch`.
- Dependencies/integration: ptrace, seccomp, audit, and syscall tracing depend on these arch implementations.
- Risks/study notes: comments are the most important content here; they define locking and task-state preconditions, making this file more interface spec than implementation.
