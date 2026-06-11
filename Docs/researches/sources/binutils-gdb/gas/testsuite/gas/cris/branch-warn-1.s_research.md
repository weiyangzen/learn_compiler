# Research: sources/binutils-gdb/gas/testsuite/gas/cris/branch-warn-1.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/branch-warn-1.s`
Purpose: warning test that an external-branch target forces 32-bit branch expansion with `-N`. Important config is `dg-options "-N"` and the `ba external_symbol` line annotated with `dg-warning`. Integration role: verifies assembler diagnostics for relaxed branch growth, not just emitted code.
