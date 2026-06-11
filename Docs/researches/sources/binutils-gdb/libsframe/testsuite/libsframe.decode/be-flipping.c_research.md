# Research: sources/binutils-gdb/libsframe/testsuite/libsframe.decode/be-flipping.c

Source group: `group-000529-669534d9b467`
Grouped report: `Docs/researches/groups/group-000529-669534d9b467_research.md`

## `sources/binutils-gdb/libsframe/testsuite/libsframe.decode/be-flipping.c`
- Basic endianness regression test for decoding a big-endian SFrame payload from fixture `DATA-BE`.
- Validates only that `sframe_decode` succeeds, there is one FDE, and that FDE reports five FREs.
- Depends on the same test harness and decoder APIs as the V3 test, but does not inspect individual FRE contents.
- Integration role: coarse smoke test for foreign-endian decode support, likely covering older/default FDE format rather than flex specifics.
- Risks/study notes: shallow coverage; a header/FDE-count-only success could still miss broken FRE flipping.
