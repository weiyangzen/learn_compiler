# Research: sources/binutils-gdb/ld/testsuite/ld-size/size-2b.c

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-size/size-2b.c`
Consumer/mutator for hidden TLS `bar`. It binds `bar@SIZE` into `bar_size` and implements `get_bar` that writes into TLS storage. Integration is the executable check path for TLS size relocations. Risk/study: visibility plus TLS makes this a stricter relocation case than plain objects.
