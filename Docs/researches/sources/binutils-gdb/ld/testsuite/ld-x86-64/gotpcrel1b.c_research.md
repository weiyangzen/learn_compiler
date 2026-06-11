# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/gotpcrel1b.c

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/gotpcrel1b.c`
Purpose: defines `foo()` printing its own function name via `printf`. Dependency is libc `printf`; integration role is providing a concrete callable symbol for GOTPCREL tests. Study note: `__FUNCTION__` makes the expected runtime output stable without extra strings.
