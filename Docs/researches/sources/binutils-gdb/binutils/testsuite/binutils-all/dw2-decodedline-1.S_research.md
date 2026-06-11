# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/dw2-decodedline-1.S

Source group: `group-000163-de7e0d212698`
Grouped report: `Docs/researches/groups/group-000163-de7e0d212698_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/dw2-decodedline-1.S`
Purpose: line-table decoding fixture using `.file` and `.loc` directives on an architecture with `l.nop` syntax. It maps `f1` to file 2 line 1 and `main` to file 1 line 2.

Important symbols/configuration: duplicate `.file` directives, two file indices, `.loc` markers, and function symbol metadata. The target assembler syntax suggests OpenRISC-like nop spelling.

Integration role: used to test decoded line output and file-index resolution. Multiple file entries and different line mappings are the key inputs.

Risks/study notes: simple source, but expected output depends on assembler-generated DWARF line sections rather than explicit manual DWARF bytes.
