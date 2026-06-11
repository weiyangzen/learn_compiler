# Research: sources/binutils-gdb/ld/testsuite/ld-tic6x/shlib-2.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/shlib-2.s`
Companion TIC6X shared-library object defining `sub` and exercising GOT/data references to weak/global/hidden symbols `a`, `b`, `c`. It loads GOT entries and a direct `c` reference after returning, making relocation presence rather than runtime execution the focus. Integration is DSO-local GOT/reference handling. Study note: some instructions appear after the `ret` delay area, which is normal for this ISA’s scheduling style and for relocation-only tests.
