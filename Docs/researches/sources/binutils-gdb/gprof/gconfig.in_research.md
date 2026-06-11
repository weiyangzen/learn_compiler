# Research: sources/binutils-gdb/gprof/gconfig.in

Source group: `group-000453-e643c65a5217`
Grouped report: `Docs/researches/groups/group-000453-e643c65a5217_research.md`

## `sources/binutils-gdb/gprof/gconfig.in`
Purpose: autoheader template for `gconfig.h`, defining feature-test and package macros consumed by `gprof.h` and platform code.

Important configuration: NLS flags, header/function probes (`HAVE_SETITIMER`, `HAVE_SYS_GMON_OUT_H`, etc.), package identity macros, and system extension macros (`_GNU_SOURCE`, `_ALL_SOURCE`, `_POSIX_PTHREAD_SEMANTICS`, `_DARWIN_USE_64_BIT_INODE`).

Dependencies/integration: generated from `configure.ac`; included after BFD headers in `gprof.h`.

Risks/study notes: feature macros influence ABI-visible libc behavior and must be consistent with the full binutils build.
