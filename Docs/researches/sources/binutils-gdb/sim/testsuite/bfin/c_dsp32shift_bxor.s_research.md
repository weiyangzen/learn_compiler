# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_bxor.s

Source group: `group-000647-5ba4ba93aafc`
Grouped report: `Docs/researches/groups/group-000647-5ba4ba93aafc_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_bxor.s`
Purpose: Tests parity/XOR-related DSP helpers `BXORSHIFT` and `BXOR`, including condition-code (`CC`) interaction and accumulator operands. Important symbols: `Rn.L = CC = BXORSHIFT(...)`, `BXOR(A0, A1, CC)`, `ASTAT`, and accumulator setup via `A0`/`A1`. Dependencies/integration: validates that bitwise reduction instructions update both register low halves and condition state consistently. Risks/study notes: the file depends on side effects through `CC` and sequential `A0` updates, so it is sensitive to simulator ordering bugs, not just pure functional output bugs.
