# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/parse/lselbug.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/lselbug.s`
- Purpose: Regression for `L%` selector parsing with parenthesized expressions.
- Important symbols/configuration: Compares `ldil/ldo L%(expr)` against unparenthesized `L%0x... | ...`.
- Dependencies/integration: Targets expression binding and selector application during immediate relocation encoding.
- Risks/study notes: Comment states older GAS generated garbage bits for the parenthesized form; this file isolates that case.
