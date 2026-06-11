# Research: sources/binutils-gdb/gdb/testsuite/gdb.modula2/unbounded1.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.modula2/unbounded1.c`
C model of a Modula-2 “unbounded” string/array descriptor: pointer plus high bound. `foo` checks `a._m2_contents[3]`, while `main` fills a 6-byte local array including NUL and passes a descriptor with `_m2_high = 4`. No dependencies. Study note: this intentionally separates allocated length from logical high bound.
