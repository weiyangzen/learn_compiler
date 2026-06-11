# Research: sources/bpf-next/tools/include/nolibc/fcntl.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/nolibc/fcntl.h`
Purpose: `open`/`openat` libc wrappers for nolibc.

Important symbols/configuration: raw `_sys_openat`, `_sys_open`; variadic `openat/open` only consume `mode` when `O_CREAT` is set.

Dependencies/integration: depends on `arch.h`, `types.h`, `sys.h` and `va_list` support reachable through included headers.

Risks/study notes: wrappers use `__NR_openat` even for plain `open`, which matches modern kernel preference. Variadic handling is intentionally minimal.
