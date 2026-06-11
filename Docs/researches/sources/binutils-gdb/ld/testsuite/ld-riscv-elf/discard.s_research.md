# Research: sources/binutils-gdb/ld/testsuite/ld-riscv-elf/discard.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/discard.s`
Defines local/global/hidden/abs/weak-undef symbols, then multiple `.discard.*` sections referencing them through GOT and data. Purpose is verifying relocations in discarded sections do not leak unwanted dynamic state. Study `_DYNAMIC` reference handling.
