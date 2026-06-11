# Research: sources/binutils-gdb/ld/testsuite/ld-vsb/define.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-vsb/define.s`
Visibility-definition helper declaring data symbols `protected`, `hidden`, and `internal` as globals, with `.type` gated off for XCOFF. Purpose is to supply symbols for visibility tests in multiple object formats. Integration is symbol-definition metadata only. Study note: visibility attributes themselves are not set here; names imply how companions may mark them.
