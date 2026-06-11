# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/regnames.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/regnames.s`
Purpose: register-name expression parsing test. Symbols/config: `cror 4*%cr7+gt,...` and `lbz r4,4(r5)`. Integration role: validates `%crN` arithmetic and plain `rN` register-name acceptance together. Risks/study: CR-field arithmetic syntax is the interesting bit.
