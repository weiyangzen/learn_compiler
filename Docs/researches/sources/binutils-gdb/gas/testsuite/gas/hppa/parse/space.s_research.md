# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/parse/space.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/space.s`
- Purpose: Miscellaneous spacing/whitespace tolerance regression for directives and operands.
- Important symbols/configuration: Contains millicode export, a standard procedure with spaced `.CALLINFO`, and `ble R%yabba(%sr4, %r0)` with irregular whitespace.
- Dependencies/integration: Tests parser robustness across directive arguments, case, and operand spacing.
- Risks/study notes: Not about semantics; it checks how forgiving the assembler is with layout.
