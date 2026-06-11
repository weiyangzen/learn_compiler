# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/filename.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/filename.cc`
Purpose: ambiguity testcase between include filenames and identifiers. Symbols/deps: includes `"includefile"`, class `C` with member `includefile`, class `D` with method `includefile()`, and scoped stops in `m()`. Role/risks/notes: name collisions are intentional; the unseen include matters only as a filename token here.
