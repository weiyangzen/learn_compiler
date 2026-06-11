# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/vsx_32byte.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/vsx_32byte.s`
Purpose: 32-byte vector pair load/store and prefixed-PC-relative coverage. Symbols/config: `lxvp/plxvp/lxvpx`, `stxvp/pstxvp/stxvpx`, with displacement, PC-relative, and indexed forms. Integration role: checks parser/relocs for 256-bit pair memory operations. Risks/study: note mixed base+disp and pure expression forms.
