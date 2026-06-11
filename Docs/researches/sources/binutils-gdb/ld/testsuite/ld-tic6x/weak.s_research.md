# Research: sources/binutils-gdb/ld/testsuite/ld-tic6x/weak.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/weak.s`
TIC6X weak-symbol relocation test. It marks `g` and `g1` weak, branches to `g`, loads through `*+B14(g1)`, materializes `g` with `mvkl/mvkh`, and emits data references to `g1` as `.long/.short/.byte`. Integration checks weak undefined/reference handling across control-flow, immediate, load, and data relocations. Risk/study: varied relocation forms make this broader than a single weak-symbol probe.
