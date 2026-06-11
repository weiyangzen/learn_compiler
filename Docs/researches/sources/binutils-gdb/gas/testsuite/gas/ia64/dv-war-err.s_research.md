# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/dv-war-err.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/dv-war-err.s`
Negative WAR hazard case focused on `p63`: a predicated branch consumes it, then `br.wtop.sptk` writes looping state before label `L`. The file is intentionally tiny because it targets a single hazard-table entry in the IA-64 analyzer. Risk is low breadth, high specificity.
