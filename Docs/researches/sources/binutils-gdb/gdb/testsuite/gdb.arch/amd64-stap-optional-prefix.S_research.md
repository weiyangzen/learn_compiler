# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-stap-optional-prefix.S

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-stap-optional-prefix.S`
Another SDT probe parser test, this time for optional size/sign prefixes and malformed forms. `main` sets up stack locations, emits probes like `(%rsp)`, `8@(%rsp)`, `-1@$-8`, and intentional failures `-7@$16`, `23-@$16`. Dependency is `<sys/sdt.h>`. Integration role is checking that GDB accepts legal optional-prefix encodings and rejects bad ones. Study note: the invalid probes are as important as the valid ones.
