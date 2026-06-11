# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-282.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-282.s`
Unconditional branch relocation emitter using `b target` and `b target+16`. Integration role is testing `JUMP26` relocation emission. Risk/study: later farcall tests cover range/veneer behavior; this one is only about emitted relocs.
