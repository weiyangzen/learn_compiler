# Research: sources/binutils-gdb/ld/testsuite/ld-srec/sr2.c

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-srec/sr2.c`
Companion S-record C source defining `e1`, `e2`, and string-indexing helpers `fn1`/`fn2`. Purpose is to supply external storage/functions referenced by `sr1.c`. Integration is simple, but together the pair exercises cross-object initialized data in S-record output. Risk/study: the string access is only to keep string constants live.
