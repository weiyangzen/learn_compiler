# Research: sources/bpf-next/tools/include/nolibc/arch-s390.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/nolibc/arch-s390.h`
Purpose: s390 low-level syscall backend plus a few arch-specific syscall wrapper overrides.

Important symbols/configuration: `__nolibc_syscall0..6`, `_start()`, `struct s390_mmap_arg_struct`, custom `_sys_mmap`, `_sys_fork`, `_sys_vfork`.

Dependencies/integration: includes Linux sched/signal/unistd headers directly because the arch overrides need syscall numbers and flags.

Risks/study notes: `mmap` uses packed-argument calling convention unique to s390; fork/vfork are implemented with `clone`. This file overrides generic wrappers later gated by `#ifndef _sys_*`.
