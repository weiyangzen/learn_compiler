# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/tls-multiobj.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/tls-multiobj.c`
Purpose: TLS test across multiple statically linked objects/DSOs. It defines main-program TLS vars, declares TLS vars from three libraries, writes all of them to distinctive values, calls `lib1_func`/`lib2_func`/`lib3_func`, then rereads main TLS vars through `use_it`. Study note: the source is checking that GDB can resolve TLS variables from several modules at once.
