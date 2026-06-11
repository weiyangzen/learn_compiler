# Research: sources/binutils-gdb/sim/testsuite/moxie/testutils.inc

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/moxie/testutils.inc`
- Purpose/config: Moxie macros for `start`, `pass`, `fail`, `exit` using `swi` trap numbers. `start` only defines `_start`, reflecting a very small runtime contract.
- Key symbols/deps/integration/risks: `pass`/`fail` write a 5-byte string and then exit with `0`; notably `fail` does not use a nonzero exit code. Integration role is test harness plumbing; that exit-code choice is a study risk if higher-level automation relies only on process status.
