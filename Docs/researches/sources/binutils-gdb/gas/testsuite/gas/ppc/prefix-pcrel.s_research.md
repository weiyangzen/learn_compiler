# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/prefix-pcrel.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/prefix-pcrel.s`
Purpose: prefixed PC-relative instruction syntax/alias coverage. Symbols/config: `pla/pli/paddi/psubi`, many huge signed 34-bit immediates, prefixed loads/stores `pl*`/`pst*` with both base+disp and pure PC-relative forms. Integration role: validates parser/disassembler equivalences for prefixed address/immediate instructions. Risks/study: excellent reference for how GAS spells prefixed PPC PC-relative operations.
