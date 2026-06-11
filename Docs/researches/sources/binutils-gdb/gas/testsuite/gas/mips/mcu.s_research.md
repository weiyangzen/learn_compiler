# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mcu.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mcu.s`
Purpose: MCU ASE regression covering `iret`, `aclr`, and `aset` with valid and invalid bit indices and offset ranges. Important configuration is `.set mcu`, `.ent/.end foo`, and `%lo(foo)` usage; risk is range checking around `2047/-2048`, full-width constants, and acceptance of symbolic offsets.
