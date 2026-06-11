# Research: sources/binutils-gdb/sim/testsuite/or1k/and.S

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/or1k/and.S`
- Purpose/config: verifies `l.and` and `l.andi` across representative masks while forcing `SPR_SR_OVE` on to ensure logical ops do not spuriously trap. Results are emitted via generic instruction-report helpers.
- Key symbols/deps/integration/risks: entirely driven by `TEST_INST_I32_I32/I16` helpers from `or1k-asm-test-helpers.h`. Integration role is pure logical-op/flag-stability coverage; immediate tests also exercise 16-bit operand handling.
