# Research: sources/binutils-gdb/ld/testsuite/ld-size/size64-2.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-size/size64-2.s`
64-bit TLS analogue of `size32-2.s`. It defines TLS `xxx` and `yyy`, then emits `.quad` size expressions including undefined `zzz`. Integration validates 64-bit TLS `@SIZE` relocations. Study note: again, TLS should not affect the numeric size, only relocation typing.
