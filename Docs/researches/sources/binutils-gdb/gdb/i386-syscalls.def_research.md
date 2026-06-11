# Research: sources/binutils-gdb/gdb/i386-syscalls.def

Source group: `group-000317-e4a599ae1f8a`
Grouped report: `Docs/researches/groups/group-000317-e4a599ae1f8a_research.md`

## `sources/binutils-gdb/gdb/i386-syscalls.def`
- Purpose: generated source-of-truth list of Linux i386 syscall numbers used by macro expansion in `i386-linux-tdep.c`.
- Important symbols: `SYSCALL(number, name)` entries from `restart_syscall` through newer entries like `mseal`, `setxattrat`, `getxattrat`, `listxattrat`, `removexattrat`.
- Dependencies: consumed by preprocessor metaprogramming to build the `enum i386_syscall`; comments record generation from Linux `arch/x86/entry/syscalls/syscall_32.tbl` for Linux v6.13.
- Integration role: decouples the syscall-number inventory from the large canonicalization switch in `i386-linux-tdep.c`, making syscall-set refreshes mostly data updates.
- Risks: if regenerated without corresponding updates to canonicalization / process-record support, newer entries may still map to `gdb_sys_no_syscall`; comments indicate this file is generated, so manual edits are likely undesirable.
- Study notes: gaps in numbering are preserved, matching kernel numbering exactly; this file is data, but it materially affects `catch syscall` and process-record behavior through the consuming switch.
