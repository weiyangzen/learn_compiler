# Research: sources/binutils-gdb/ld/testsuite/ld-size/size-5b.c

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-size/size-5b.c`
TLS companion defining `bar@SIZE`/`foo@SIZE` accessors and mutating the TLS arrays. Purpose is to prove that size relocation aliases and real TLS object accesses coexist. Important functions are `bar_size1/2` and `foo_size1/2`. Risk/study: returning `char *` as a size carrier is again the key ABI oddity.
