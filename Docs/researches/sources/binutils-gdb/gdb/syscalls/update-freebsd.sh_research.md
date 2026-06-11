# Research: sources/binutils-gdb/gdb/syscalls/update-freebsd.sh

Source group: `group-000364-5bc7f47b5537`
Grouped report: `Docs/researches/groups/group-000364-5bc7f47b5537_research.md`

## `sources/binutils-gdb/gdb/syscalls/update-freebsd.sh`
- Purpose: regenerates `freebsd.xml` from FreeBSD’s generated `sys/sys/syscall.h`.
- Important symbols/configuration: validates a single path argument, writes `freebsd.xml.tmp`, uses `awk` rules for normal `#define SYS_*`, obsolete-comment forms, and versioned `freebsdN_*` aliases, then finishes with `../../move-if-change`.
- Dependencies/integration/risks/study notes: depends on `sh`, `awk`, `date`, the exact FreeBSD header/comment format, and `move-if-change`; parser logic is format-sensitive and may silently miss entries if the upstream comment wording changes.
