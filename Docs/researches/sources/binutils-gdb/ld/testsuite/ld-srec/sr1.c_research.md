# Research: sources/binutils-gdb/ld/testsuite/ld-srec/sr1.c

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-srec/sr1.c`
S-record format C test main. It mixes global/static initialized and zero-init data, string constants, and external calls `fn1`/`fn2`, then returns a sum including external vars `e1`, `e2`. Integration role is to make sure linker can emit correct S-records for ordinary C data/code patterns. Study note: `__main` is supplied as an empty stub for bare runtime compatibility.
