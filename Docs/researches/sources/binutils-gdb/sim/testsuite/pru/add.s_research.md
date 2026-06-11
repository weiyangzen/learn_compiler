# Research: sources/binutils-gdb/sim/testsuite/pru/add.s

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/pru/add.s`
- Purpose/config: PRU arithmetic smoke test for `add` plus conditional branches `qbne/qblt/qbgt`. It verifies exact equality to `33` and signed/ordered branch outcomes around that result.
- Key symbols/deps/integration/risks: depends on local `testutils.inc` via `start/pass/fail`; control flow intentionally includes an unreachable `fail` between labels to catch bad jumps. Good minimal PRU simulator sanity test, but not broad coverage.
