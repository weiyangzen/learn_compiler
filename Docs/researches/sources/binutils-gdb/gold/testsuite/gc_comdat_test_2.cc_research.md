# Research: sources/binutils-gdb/gold/testsuite/gc_comdat_test_2.cc

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/gc_comdat_test_2.cc`
Defines the same template `GetMax` and function `foo()` using it. Together with `_1.cc`, it creates duplicate COMDAT/template material so the linker can keep one copy while still discarding unreachable pieces.
