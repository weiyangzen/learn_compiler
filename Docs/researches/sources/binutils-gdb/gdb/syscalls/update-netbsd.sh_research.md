# Research: sources/binutils-gdb/gdb/syscalls/update-netbsd.sh

Source group: `group-000364-5bc7f47b5537`
Grouped report: `Docs/researches/groups/group-000364-5bc7f47b5537_research.md`

## `sources/binutils-gdb/gdb/syscalls/update-netbsd.sh`
- Purpose: regenerates `netbsd.xml` from NetBSD’s generated `sys/sys/syscall.h`.
- Important symbols/configuration: like the FreeBSD script, but with extra `awk` skip rules for `_SYS_SYSCALL_H_`, `MAXSYSARGS`, `NSYSENT`, and similar header noise; emits aliases for versioned `netbsdN_*` names and writes through `move-if-change`.
- Dependencies/integration/risks/study notes: depends on NetBSD header formatting and exact comment text for obsolete/versioned syscalls; this is a lightweight parser, not a robust grammar, so upstream formatting drift is the main failure mode.
