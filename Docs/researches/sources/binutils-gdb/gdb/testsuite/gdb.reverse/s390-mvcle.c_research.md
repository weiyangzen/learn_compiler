# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/s390-mvcle.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/s390-mvcle.c`
s390-specific reverse test for the string instruction `mvcle`, using fixed registers `r2`-`r5` and a retry loop on overflow (`jo 0b`). Globals `dst` and `src` provide large visible memory effects; risk is complete architecture specificity.
