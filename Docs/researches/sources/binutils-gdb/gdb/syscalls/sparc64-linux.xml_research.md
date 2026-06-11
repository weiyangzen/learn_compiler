# Research: sources/binutils-gdb/gdb/syscalls/sparc64-linux.xml

Source group: `group-000364-5bc7f47b5537`
Grouped report: `Docs/researches/groups/group-000364-5bc7f47b5537_research.md`

## `sources/binutils-gdb/gdb/syscalls/sparc64-linux.xml`
- Purpose: concrete SPARC64 Linux syscall description used by GDB, enriched with `groups="..."` classifications for many calls.
- Important content: same syscall-number space as the SPARC64 kernel table, but adds categories like `descriptor`, `file`, `network`, `memory`, `process`, `signal`, and `ipc`; notable 64-bit-specific entries include `memory_ordering`, `utrap_install`, and `semtimedop`.
- Dependencies/integration/risks/study notes: depends on `gdb-syscalls.dtd` and a generation pipeline that combines numbers with default grouping data; some syscalls remain ungrouped, so consumers cannot assume `groups` is always present.
