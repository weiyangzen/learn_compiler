# Research: sources/binutils-gdb/sim/testsuite/mips/r6-llsc-wp.s

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/mips/r6-llsc-wp.s`
- Purpose/config: 32-bit R6 paired LL/SC coverage for `llwp/scwp` only, with 8-byte alignment and minimal fixture data. Expected outcome is plain `pass`.
- Key symbols/deps/integration/risks: same utility pattern as the 64-bit variant but only checks dword-pair paths. This is a focused simulator regression for paired-word atomics; coverage omits failure cases and reservation loss scenarios.
