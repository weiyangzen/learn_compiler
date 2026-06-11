# Research: sources/binutils-gdb/ld/testsuite/ld-size/size-6b.c

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-size/size-6b.c`
Defines plain global `bar[10]` and mutator `set_bar`. Purpose is to supply a real object for the direct `@SIZE` alias test. Integration is trivial. Risk/study: no visibility attributes here, so this is the baseline global case.
