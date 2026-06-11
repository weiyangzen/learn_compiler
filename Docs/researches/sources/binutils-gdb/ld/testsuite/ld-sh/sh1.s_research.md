# Research: sources/binutils-gdb/ld/testsuite/ld-sh/sh1.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/sh1.s`
SH call/jump relocation test using `.uses` annotations around `jsr`/`jmp` through a literal-loaded address. Symbols `foo`, `L1`, `L2`, and `bar` create a local call target via `.long bar`; `_uses` hints are important because they associate relocations with call sites for relaxation/stub logic. Integration is linker handling of SH long-call patterns and branch usage metadata. Risk/study: `.uses` is the unusual feature here and worth understanding separately.
