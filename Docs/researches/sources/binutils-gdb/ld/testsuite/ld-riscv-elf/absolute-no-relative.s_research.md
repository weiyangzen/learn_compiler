# Research: sources/binutils-gdb/ld/testsuite/ld-riscv-elf/absolute-no-relative.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/absolute-no-relative.s`
RISC-V `lga` accesses to absolute symbol aliases `symbol_abs` and `__symbol_abs__`, with `.set symbol_abs,0x100`. Purpose is ensuring absolute symbols do not become relative relocations.
