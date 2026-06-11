# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/opc-f.pl

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/opc-f.pl`
Purpose: Perl generator for IA-64 floating-point opcode coverage from `_start`, spanning arithmetic, compare/classify, approximation, min/max, merge/logical, conversions, and FP control ops. Important symbols/config: `@sf` controls suffix variants `.s0`..`.s3`; `@cmp` and `@fctype` drive `fcmp*`/`fpcmp*` and `fclass*` expansions. Integration role: emits `opc-f.s`, keeping a huge suffix matrix maintainable. Risks/study notes: generator assumes suffix combinatorics are uniform; ISA exceptions would need explicit special-casing.
