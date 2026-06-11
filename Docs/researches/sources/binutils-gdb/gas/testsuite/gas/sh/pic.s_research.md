# Research: sources/binutils-gdb/gas/testsuite/gas/sh/pic.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/pic.s`
Purpose: SH PIC relocation and call-sequence coverage. Important symbols/config: GOT base via `.Lgot`, relocations `@GOT`, `@GOTOFF`, `@PLT`, and two hand-written old/new PLT delta formulas around `.LPLTcall_old` and `.LPLTcall_new`. Dependencies/integration: assembler must preserve relocation expressions rather than over-folding them, and must accept PIC calling idioms. Risks/study notes: the old/new PLT formulas are subtle ABI regression tripwires.
