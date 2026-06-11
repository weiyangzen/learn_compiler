# Research: sources/binutils-gdb/sim/testsuite/mips/r6-forbidden.s

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/mips/r6-forbidden.s`
- Purpose/config: negative test for R6 forbidden-slot behavior; expected output is an illegal-instruction stop, not `pass`. It distinguishes taken-branch, not-taken-branch, and branch-in-forbidden-slot cases.
- Key symbols/deps/integration/risks: uses only `testutils.inc`; `beqzalc`, `blezc`, and `bc` are arranged so the third case should fault. Integration role is exception-model verification for the simulator; study note is that “success” here means trap text matches the harness expectation, and the file intentionally routes all normal exits to `fail`.
