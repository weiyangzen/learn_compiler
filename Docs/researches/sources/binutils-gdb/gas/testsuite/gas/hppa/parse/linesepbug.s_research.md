# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/parse/linesepbug.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/linesepbug.s`
- Purpose: Regression for `!` line separators interacting with directives.
- Important symbols/configuration: `foo:` followed by `.WORD 0 !.IMPORT $bar$,DATA`.
- Dependencies/integration: Tests whether the separator splits pseudo-ops correctly on one logical line.
- Risks/study notes: Tiny but parser-sensitive; failure mode is mis-tokenization of the second directive.
