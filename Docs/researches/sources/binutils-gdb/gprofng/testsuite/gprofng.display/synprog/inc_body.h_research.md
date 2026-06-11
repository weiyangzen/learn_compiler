# Research: sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/inc_body.h

Source group: `group-000477-8354494aa1e9`
Grouped report: `Docs/researches/groups/group-000477-8354494aa1e9_research.md`

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/inc_body.h`
Header fragment containing only a loop body block that burns CPU with `volatile float x` and `jmax = n * 2000000`; it exists to be textually inserted into other functions for attribution tests. It depends on an in-scope `n` and valid statement context, so the study note is that it is not a standalone API header but a deliberate preprocessor splice unit.
