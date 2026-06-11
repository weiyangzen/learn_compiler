# Research: sources/binutils-gdb/ld/testsuite/ld-sh/refdbglib.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/refdbglib.s`
Library-side companion for `refdbg.s`, defining object `foo` with value `1`. Purpose is to supply the target of the debug-section reference under linking with another object/library. Integration is simple symbol resolution for the debug relocation test. Study note: the actual runtime contents are irrelevant; symbol presence and type matter.
