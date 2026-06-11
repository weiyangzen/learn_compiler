# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/dv-entry-err.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/dv-entry-err.s`
Negative DV test for multiple-path reasoning on predicated writes to `r4` and `r5`, with comments documenting which WAW should or should not be avoided. The labels `L` and the compare-generated predicates make this a control-flow/hazard-analysis regression rather than an encoding test. Study note: the comments are essential because the hazard expectation depends on path sensitivity.
