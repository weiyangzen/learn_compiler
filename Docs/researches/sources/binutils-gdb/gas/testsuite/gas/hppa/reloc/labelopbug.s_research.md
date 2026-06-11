# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/labelopbug.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/labelopbug.s`
- Purpose: Local-label operand relocation regression.
- Important symbols/configuration: Loads addresses of `L$0007` and `L$0002` with `ldil/ldo`, stores one on stack, compares against `%r29`, and branches through locals.
- Dependencies/integration: Exercises local-label symbol resolution in immediate operands and comparisons.
- Risks/study notes: Good small file for label-address materialization.
