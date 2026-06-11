# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/bc.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/bc.s`
Purpose: conditional-branch field legality test driven by macros. Symbols/config: macros `err/errat/erry` conditionally emit instructions based on `AT`/`Y` macros, then exhaustive `bc/bcctr/bclr` and optional `bctar` BO-field cases. Integration role: checks reserved/illegal BO combinations for different CPUs/features. Risks/study: comments encode the branch-control rules; this file is more about architectural validation than syntax.
