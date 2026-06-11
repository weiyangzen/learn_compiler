# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-nf.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-nf.s`
Extremely large APX `{nf}` corpus covering arithmetic, BMI/BMI2, unary ops, div/imul, shifts, rotates, `shld/shrd`, `lzcnt/popcnt/tzcnt`, both syntaxes, and an `optimize` subsection; role is comprehensive no-flags-prefix coverage and optimization-boundary documentation; risk is huge combinatorial surface where one encoding shortcut can regress many cases.
