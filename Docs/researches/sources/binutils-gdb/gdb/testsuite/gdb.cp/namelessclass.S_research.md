# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/namelessclass.S

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/namelessclass.S`
Purpose: pre-generated assembly/DWARF fixture for a lambda/nameless-class regression. Symbols/deps: contains machine code and DWARF entries for `A`, `A::doit`, templated `fudge`, and the lambda call operator. Role/risks/notes: compiler independence is the main benefit; study should focus on emitted names/line tables, not handwritten logic.
