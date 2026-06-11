# Research: sources/binutils-gdb/gdb/syscalls/sparc-linux.xml.in

Source group: `group-000364-5bc7f47b5537`
Grouped report: `Docs/researches/groups/group-000364-5bc7f47b5537_research.md`

## `sources/binutils-gdb/gdb/syscalls/sparc-linux.xml.in`
- Purpose: generated 32-bit SPARC Linux syscall table for GDB, containing only `<syscall name="..." number="..."/>` entries under `<syscalls_info>`.
- Important content: sourced from `arch/sparc/kernel/syscalls/syscall.tbl`; includes many 32-bit compat names (`*32` forms), newer `*_time64` syscalls, and preserves kernel numbering gaps by omission rather than placeholders.
- Dependencies/integration/risks/study notes: depends on `gdb-syscalls.dtd` and Linux kernel syscall-table format; no `groups` metadata is present here, so any categorization must happen in a later step; manual edits would drift from the kernel source quickly.
