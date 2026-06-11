# Research: sources/binutils-gdb/gas/testsuite/gas/i386/movrs-inval.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/movrs-inval.s`
Purpose: negative test for illegal 32-bit `movrs`/`vmovrs*` forms. Important symbols/config: `_start`, large SIB address off `%esp,%esi,8`, disallowed destination sizes and ZMM mask forms; integration role: semantic rejection of unsupported operand combinations; risks/study notes: this is more about extension/mode legality than address syntax.
