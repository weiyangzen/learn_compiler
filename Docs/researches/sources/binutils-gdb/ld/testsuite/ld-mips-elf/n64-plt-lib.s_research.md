# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/n64-plt-lib.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/n64-plt-lib.s`
Tiny N64 PIC library callee defining `bar` under `.abicalls`; body is just `jr $31`. Used as PLT target from another object. Risk is minimal; study the bare function metadata (`.frame/.mask/.fmask`) and N64 ABI call shape.
