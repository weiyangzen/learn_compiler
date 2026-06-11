# Research: sources/binutils-gdb/gas/testsuite/gas/macros/altmacro.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/macros/altmacro.s`
Tests `.altmacro` behavior with `LOCAL` inside macros, including a deliberately perverse case where both the directive and local symbol are named `local`. Important symbols are macros `ABC`, `EDF`, and `GHI`, all using `.print` for visible expansion effects. Study note: this is a parser/scope test for alternate macro mode, derived from PR 11507 per comment.
