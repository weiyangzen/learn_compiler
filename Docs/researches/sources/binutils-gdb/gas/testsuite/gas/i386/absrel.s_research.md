# Research: sources/binutils-gdb/gas/testsuite/gas/i386/absrel.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/absrel.s`
Broad relocation-expression matrix defining absolute symbols (`abs`, `abs2`), local/global text symbols (`loc`, `glob`, `loc2`, `glob2`), extern/weak/common/data symbols, then using many `mov symbol-or-difference,%eax` forms. Its role is to validate absolute vs relocatable expression folding, `.org` effects, symbol assignment, and data/text cross-section references; risk is silent misclassification of expressions into absolute or relocatable forms.
