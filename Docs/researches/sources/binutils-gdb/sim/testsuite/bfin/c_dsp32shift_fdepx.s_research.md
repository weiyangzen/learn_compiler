# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_fdepx.s

Source group: `group-000647-5ba4ba93aafc`
Grouped report: `Docs/researches/groups/group-000647-5ba4ba93aafc_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_fdepx.s`
Purpose: Verifies field deposit behavior via `DEPOSIT`, including sign-extension mode `(X)`. Important symbols: `DEPOSIT( Ra, Rb )`, optional `(X)`, and patterned operands chosen to show inserted-field placement and sign propagation. Dependencies/integration: this belongs to the bitfield-manipulation subset of the DSP shift unit and complements `EXTRACT`. Risks/study notes: exact field boundaries are implicit in outputs rather than spelled out, so the test is valuable mainly as a concrete opcode oracle.
