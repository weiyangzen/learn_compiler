# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/ppc64-break-on-_exit-main.c

Source group: `group-000370-e499b4997828`
Grouped report: `Docs/researches/groups/group-000370-e499b4997828_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/ppc64-break-on-_exit-main.c`
Purpose: tiny caller that invokes `_exit(22)` and defines TLS symbol `__libc_errno`. Integration role is with the custom `_exit` implementation files to test break-on-`_exit` behavior on ppc64. Risk/study note: the TLS symbol name mirrors glibc internals intentionally.
