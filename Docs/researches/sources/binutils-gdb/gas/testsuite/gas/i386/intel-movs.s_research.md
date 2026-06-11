# Research: sources/binutils-gdb/gas/testsuite/gas/i386/intel-movs.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/intel-movs.s`
Purpose: Intel-syntax `movs*` string-instruction parser coverage parallel to `intel-cmps.s`. Important symbols/config: conditional aliases `adi`/`asi`, explicit `es:`/`fs:` operands, `movsb/movsw/movsd/movsq`; integration role: verifies acceptance of explicit operand spellings for implicit string moves; risks/study notes: compare with `intel-cmps.s`; both exist to test parser permissiveness more than codegen diversity.
