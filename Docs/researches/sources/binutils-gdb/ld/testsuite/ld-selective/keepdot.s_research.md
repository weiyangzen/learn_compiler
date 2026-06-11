# Research: sources/binutils-gdb/ld/testsuite/ld-selective/keepdot.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-selective/keepdot.s`
Purpose: selective-linking/debug-section test with `.stabs` records in `.text`, `.myinit`, and `.mytext.baz`, plus `_start`, `_bar`, `_baz`. Integration role: checks that section GC/selection preserves dotted custom sections and associated debug references correctly. Risk: debug records reference function symbols by name and address, so stale debug could expose bugs.
