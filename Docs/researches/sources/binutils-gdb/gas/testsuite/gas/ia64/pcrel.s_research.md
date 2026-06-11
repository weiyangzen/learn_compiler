# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/pcrel.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/pcrel.s`
Purpose: macro-driven test of PC-relative and expression-based operands across instructions and data directives. Important symbols/config: macros `begin/end` build per-op sections and labels; `m1`..`m6` vary expressions like `_e&op - _&op`, `@pcrel(esym)`, `esym - .`, and literal `0`. Integration role: checks GAS expression folding and relocation choice for `mov`, `movl`, `data8`, and `data4`. Risks/study notes: depends heavily on `.altmacro` token pasting and per-section label arithmetic.
