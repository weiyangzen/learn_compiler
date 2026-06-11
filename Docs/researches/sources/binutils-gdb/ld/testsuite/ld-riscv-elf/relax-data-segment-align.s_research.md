# Research: sources/binutils-gdb/ld/testsuite/ld-riscv-elf/relax-data-segment-align.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/relax-data-segment-align.s`
Large number of `lla a0,symbol` in text, rodata symbol set via `.set` with addend, and sizable aligned `.data`. Purpose is ensuring relaxation doesn’t break data-segment alignment/layout.
