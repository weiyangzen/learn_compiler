# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-bp-locations.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-bp-locations.c`
Overload-resolution target for Python breakpoint-location APIs. It defines both `short add(short,short)` and `int add(int,int)`, then calls each in `main`. Depends on C++ overloads despite `.c` extension in the prompt text; the syntax implies C++ compilation. Study focus is multiple locations for one spec.
