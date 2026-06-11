# Research: sources/binutils-gdb/ld/testsuite/ld-size/size-3a.c

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-size/size-3a.c`
Single-TU definition of hidden `bar[10]` plus `bar@SIZE` export as `bar_size`. Purpose is testing size relocation against a symbol defined in the same object. Integration role is local-resolution coverage. Risk/study: because definition and use are co-located, linker may resolve this earlier than cross-object cases.
