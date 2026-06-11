# Research: sources/binutils-gdb/ld/testsuite/ld-size/size32-2.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-size/size32-2.s`
32-bit `@SIZE` test against TLS symbols in a shared object. It defines TLS objects `xxx` and `yyy`, then emits `.long xxx@SIZE`, `.long yyy@SIZE`, and undefined `zzz@SIZE` plus arithmetic forms. Integration checks that TLS object sizes are still ordinary size metadata from the linker’s perspective. Study note: the difference from non-TLS cases is section/type, not expected numeric result.
