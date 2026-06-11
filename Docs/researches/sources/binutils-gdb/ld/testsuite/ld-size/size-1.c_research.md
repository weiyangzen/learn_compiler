# Research: sources/binutils-gdb/ld/testsuite/ld-size/size-1.c

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-size/size-1.c`
Driver for `@SIZE` on a hidden non-TLS object defined elsewhere. It expects exported `bar_size` to equal `10` and prints `OK` if so. Integration depends on a companion object exposing `bar@SIZE` as a pointer-valued variable. Study note: these tests treat the symbol-size value as an address-sized integer via a data symbol, not via `sizeof` in the same TU.
