# Research: sources/binutils-gdb/gas/testsuite/gas/m32r/m32rx.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m32r/m32rx.s`
Purpose: extensive M32RX instruction and parallelization test suite. Important symbols/config: new mnemonics (`bcl`, `cmpz`, `maclh1`, `mulwu1`, `rac`, `sadd`, private instructions), many explicit and implicit parallel pairs, hazard cases, and relaxable-branch interactions. Dependencies/integration: exercises opcode tables plus the assembler’s automatic/forced parallelization logic. Risks/study notes: this is one of the richer behavioral assembler tests because scheduling legality matters, not just encoding.
