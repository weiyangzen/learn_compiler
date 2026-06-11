# Research: sources/binutils-gdb/gold/testsuite/file_in_many_sections_test.sh

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/file_in_many_sections_test.sh`
Very small checker that greps output for `file_in_many_sections.c`. Despite the stale comment about `.text.hot` grouping, the actual visible behavior tested is simply that the file symbol/name survives in output.
