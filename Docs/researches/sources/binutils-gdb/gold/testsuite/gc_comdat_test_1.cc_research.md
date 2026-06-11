# Research: sources/binutils-gdb/gold/testsuite/gc_comdat_test_1.cc

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/gc_comdat_test_1.cc`
Defines template `GetMax`, function `bar()` using it, and trivial `main()`. The comment says the kept COMDAT function for `GetMax` is garbage here, so this TU supplies a discardable instantiation/use pattern.
