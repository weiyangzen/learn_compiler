# Research: sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-gotoffi20-static.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-gotoffi20-static.s`
Static version of the `@GOTOFF` immediate data access test. `_start` uses the same code, with a local 4-byte object `foo`. Integration role is verifying final-executable relocation folding for GOT-base-relative data addressing. Study note: compare with `@GOT` tests to distinguish offset-vs-entry semantics.
