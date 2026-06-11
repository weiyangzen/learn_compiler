# Research: sources/binutils-gdb/gold/testsuite/dynamic_list_lib1.cc

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/dynamic_list_lib1.cc`
Override library exporting `foo()` and `bar()` that both return `"override"`. Its purpose is to be preloaded/resolved against `dynamic_list_lib2.cc` so the linker’s dynamic-list policy decides which override actually wins.
