# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/multi-got-no-shared-1.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/multi-got-no-shared-1.s`
PIC/MIPS non-shared multi-GOT stress input: macro `one_sym` emits thousands of global `sym_1_*` labels, each with `la` to itself, inside `func1` with `.cpload/.cprestore`. Depends on MIPS PIC GP setup; role is forcing large GOT allocation and self-reloc processing. Risk/study: symbol-count explosion and ABI-sensitive GP handling.
