# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-14b.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-14b.s`
Defines global IFUNC `foo` for the hidden-caller tests. It supplies the actual `%gnu_indirect_function` body referenced by `14a.s` and `14c.s`. Risk/study: split declaration/definition can reveal symbol-table merging bugs.
