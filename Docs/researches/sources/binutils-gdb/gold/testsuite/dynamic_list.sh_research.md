# Research: sources/binutils-gdb/gold/testsuite/dynamic_list.sh

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/dynamic_list.sh`
Checker for `--dynamic-list` and related options, expecting selected functions, methods, RTTI symbols, and data (`t20v`) to appear in dynamic output. It uses names from `basic_test.cc`, so its integration role is symbol-visibility verification rather than runtime behavior.
