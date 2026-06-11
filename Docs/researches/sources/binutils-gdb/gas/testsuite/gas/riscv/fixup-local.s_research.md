# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/fixup-local.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/fixup-local.s`
Purpose: relocation/fixup coverage for local labels, globals, and explicit `%pcrel_hi/%pcrel_lo` pairs. Important symbols are `foo`, `bar`, `.LL0`-`.LL3`; the file mixes `la/lh/sh` macro forms with raw AUIPC+LO relocations. Dependencies are symbol classification and fixup pairing; risk is local-label resolution, pcrel-lo anchor matching, or store/load macro relocation bugs.
