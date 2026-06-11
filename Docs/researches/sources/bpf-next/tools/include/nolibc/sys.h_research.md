# Research: sources/bpf-next/tools/include/nolibc/sys.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/nolibc/sys.h`
Purpose: main syscall wrapper layer: raw `_sys_*` helpers plus libc-style wrappers that set `errno`.

Important symbols/configuration: `__sysret`, `__nolibc_enosys`, wrappers for process/filesystem/memory/fd syscalls (`brk`, `chdir`, `close`, `dup*`, `execve`, `fork/vfork`, `getpid`, `lseek`, `mkdir`, `pipe2`, `read`, `write`, `unlink`, `memfd_create`, etc.).

Dependencies/integration: includes Linux syscall-number and UAPI headers plus nolibc errno/types/stdarg. Nearly all higher-level nolibc headers depend on this layer.

Risks/study notes: architecture-specific overrides are supported via `#ifndef _sys_*`. Pointer-return syscalls like `mmap` are intentionally handled elsewhere because `__sysret` only fits signed scalar returns.
