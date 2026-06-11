# Research: sources/binutils-gdb/ld/testsuite/ld-riscv-elf/relax-twice-2.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/relax-twice-2.s`
More complex PIC object with string literal, `relaxme`, versioned `foobar_new`/`foobar_old`, and a call to `foobar@plt`. Purpose is multi-pass relaxation after versioned symbol resolution. Study call sites and stack frame sizes.
