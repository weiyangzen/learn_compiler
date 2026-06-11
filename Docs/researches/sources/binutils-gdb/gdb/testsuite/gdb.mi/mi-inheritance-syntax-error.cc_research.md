# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-inheritance-syntax-error.cc

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-inheritance-syntax-error.cc`
Regression fixture for `-var-info-path-expression` syntax around inheritance: `C` derives from `A`, sets inherited `a` in the constructor, and mutates `z` in `testLocation()`. The important point is exposing base-member paths on a derived object, not the execution.
