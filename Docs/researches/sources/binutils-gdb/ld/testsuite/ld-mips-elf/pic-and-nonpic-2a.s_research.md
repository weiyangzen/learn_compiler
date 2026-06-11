# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-2a.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-2a.s`
Minimal non-PIC starter calling external `foo`. Used with a versioned provider object to test symbol-version-aware call relocation. Study how `jal foo` binds when only `foo@@V2` is provided indirectly.
