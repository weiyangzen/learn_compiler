# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-21.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-21.s`
Hidden global IFUNC accessed through GOT from `bar`. It checks that even hidden IFUNCs may still need specific GOT/IRELATIVE treatment. Study note: unlike ordinary hidden functions, IFUNC address fetches are special because of resolver indirection.
