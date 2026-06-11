# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/parse/regpopbug.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/regpopbug.s`
- Purpose: Register pseudo-op parsing and symbol arithmetic regression.
- Important symbols/configuration: Defines aliases with `.reg` (`r0`, `shift`, `fpreg10`, `shift2`) and an `.equ` expression `yabba: .equ r0 + shift`.
- Dependencies/integration: Exercises register-name symbols in expressions.
- Risks/study notes: Important because `.reg` symbols are not normal constants; assembler must preserve their semantics in `.equ`.
