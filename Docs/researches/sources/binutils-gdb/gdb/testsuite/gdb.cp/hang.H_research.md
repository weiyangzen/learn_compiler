# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/hang.H

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/hang.H`
Purpose: forward-declaration/nested-type header for a historical hang regression. Symbols/deps: `A` points to global `struct B` while `C` defines nested `struct B`. Role/risks/notes: the global/nested name collision is intentional.
