# Research: sources/binutils-gdb/ld/testsuite/ld-kvx/farcall-back.s

Source group: `group-000500-f7538d6fa834`
Grouped report: `Docs/researches/groups/group-000500-f7538d6fa834_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-kvx/farcall-back.s`
Purpose: KVX far-call/goto stress case with `.text` near 0x1000 and `.foo` far away at 0x80001000, plus back-edge to `_back`. It tests veneer insertion for out-of-range calls/gotos across distant sections.
