# Research: sources/binutils-gdb/ld/testsuite/ld-sparc/got-def.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sparc/got-def.s`
SPARC PIC helper returning the GOT base. Key symbols are `.LLGETPC0` for PC materialization and function `got`, which builds `_GLOBAL_OFFSET_TABLE_` in `%l7` and returns it in `%o0`. Integration role is validating GOT setup sequences and/or providing a callable probe in other tests. Risk/study: the `-4/+4` offsets reflect classic SPARC GOT computation idioms.
