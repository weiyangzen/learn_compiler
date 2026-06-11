# Research: sources/binutils-gdb/gas/testsuite/gas/cris/pushpopv32.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/pushpopv32.s`
Purpose: proves that raw stack-manipulation sequences on v32 are assembled as ordinary instructions, not rewritten as `push`/`pop` macros. Uses `subq`, `move.d [sp+]`, and `move [sp+],srp`. Integration role: complements the explicit v32 error tests with accepted canonical forms.
