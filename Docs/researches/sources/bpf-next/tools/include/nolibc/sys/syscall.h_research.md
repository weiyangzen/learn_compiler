# Research: sources/bpf-next/tools/include/nolibc/sys/syscall.h

Source group: `group-004421-0353b54b6902`
Grouped report: `Docs/researches/groups/group-004421-0353b54b6902_research.md`

## `sources/bpf-next/tools/include/nolibc/sys/syscall.h`
- Purpose: variadic macro front-end for issuing raw nolibc syscalls and wrapping them with `__sysret`.
- Important symbols: argument-count macros `___nolibc_syscall_narg`, `__nolibc_syscall_narg`, dispatch macros `_syscall(...)`, `syscall(...)`.
- Dependencies: relies on lower-level `__nolibc_syscall0..6` and `__sysret`, provided elsewhere through `nolibc.h`.
- Integration role: gives consumers a generic `syscall(...)` equivalent without writing per-arity wrappers.
- Risks/study notes: arity support is capped at 6 arguments, matching Linux syscall ABI; type-safety is entirely macro-based.
