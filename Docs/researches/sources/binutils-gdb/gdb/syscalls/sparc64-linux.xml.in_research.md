# Research: sources/binutils-gdb/gdb/syscalls/sparc64-linux.xml.in

Source group: `group-000364-5bc7f47b5537`
Grouped report: `Docs/researches/groups/group-000364-5bc7f47b5537_research.md`

## `sources/binutils-gdb/gdb/syscalls/sparc64-linux.xml.in`
- Purpose: generated raw SPARC64 Linux syscall-number table, analogous to the 32-bit `.xml.in` but for the `common 64` ABI.
- Important content: sourced from `arch/sparc/kernel/syscalls/syscall.tbl`; omits 32-bit compat syscall names, includes 64-bit-only names like `memory_ordering`, `utrap_install`, and modern calls through `removexattrat`.
- Dependencies/integration/risks/study notes: depends on `gdb-syscalls.dtd` and kernel-table stability; unlike `sparc64-linux.xml`, this file has no `groups` attributes, so it is the numeric baseline rather than the richer final metadata form.
