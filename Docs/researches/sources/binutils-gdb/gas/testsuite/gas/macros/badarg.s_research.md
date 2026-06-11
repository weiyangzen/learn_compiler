# Research: sources/binutils-gdb/gas/testsuite/gas/macros/badarg.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/macros/badarg.s`
Negative parser suite for malformed `.macro` declarations and illegal argument qualifiers: missing names, duplicate commas, duplicate argument names, `local` collisions in `.altmacro`, and invalid `: req/vararg/default` combinations. It is a concentrated syntax-validator test with many intentionally bad definitions. Study note: treat it as the visible grammar boundary file for macro parameter declarations.
