# Research: sources/binutils-gdb/ld/testsuite/ld-shared/sh2.c

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-shared/sh2.c`
Secondary shared-library file defining `shlibvar2`, `shlib_shlibcalled`, and fallback `shlib_overriddencall2`. Purpose is to provide intra-DSO references consumed by `sh1.c`. Integration tests whether another object inside the same shared library is seen correctly and whether override behavior changes when the main program defines the same symbol. Study note: keeping some definitions in a separate object is what makes shared-library internal binding observable.
