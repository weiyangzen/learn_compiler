# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/incomplete-type-overload.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/incomplete-type-overload.cc`
Purpose: overload/search testcase where some types are incomplete or only partially used. Symbols/deps: `base`, `complete`, `incomplete`, globals `comp/cp/inc/ip`, `foo(base*)`, and asm labels `foo_label`/`main_label`. Role/risks/notes: labels give stable probe points; most of the value is in type names and pointer globals.
