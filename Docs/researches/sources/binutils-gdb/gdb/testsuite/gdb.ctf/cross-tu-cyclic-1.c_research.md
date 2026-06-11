# Research: sources/binutils-gdb/gdb/testsuite/gdb.ctf/cross-tu-cyclic-1.c

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.ctf/cross-tu-cyclic-1.c`
Purpose: cross-TU cyclic type fixture for CTF generation/reading. It forward-declares `struct A`, defines `struct B` containing `struct A*`, then defines `struct A` containing `struct B*`; static `foo` is marked `used` to keep the type graph. Study note: tests cycle resolution rather than runtime.
