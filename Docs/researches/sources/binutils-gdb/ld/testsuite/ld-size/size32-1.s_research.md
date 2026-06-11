# Research: sources/binutils-gdb/ld/testsuite/ld-size/size32-1.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-size/size32-1.s`
32-bit assembly test for `@SIZE` relocations in shared objects. It emits `.long` expressions using `xxx@SIZE`, arithmetic variants, and object symbols `yyy` plus undefined `zzz`. Integration role is checking dynamic/static handling of size relocations, addends, and undefined symbols in 32-bit data records. Risk/study: `@SIZE` on undefined `zzz` is deliberate and should reveal fallback/relocation behavior.
