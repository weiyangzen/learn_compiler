# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/fpcmpshl.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/fpcmpshl.s`
Purpose: positive coverage for FPCMP*SHL instruction family. Important symbols/config: `fpcmpule/ugt/eq/ne` for 8/16/32, plus `de` and `ur` variants; immediates are expressed as literals and foldable arithmetic. Dependencies/integration: tests expression folding in immediate operands as well as opcode recognition. Risks/study notes: the arithmetic immediates ensure the parser is not restricted to raw numerals.
