# Research: sources/binutils-gdb/gold/testsuite/merge_string_literals_2.cc

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/merge_string_literals_2.cc`
Purpose: second producer mirroring file 1 via `bar2()` and `bar2_short()`. Integration is to create identical literal pools in a separate object file so the linker can merge them. Risk/study: function bodies are otherwise irrelevant.
