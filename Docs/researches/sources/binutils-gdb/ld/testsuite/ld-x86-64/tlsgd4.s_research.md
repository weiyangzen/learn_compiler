# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/tlsgd4.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/tlsgd4.s`
Purpose: TLSGD sequence with extra `.word 0x6666`/`rex64` before call and local `foo`. Integration role is canonical extended-sequence test for GD relaxation. Study note: paired with `tlsgd3.s` to isolate prefix effects.
