# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_pack.s

Source group: `group-000647-5ba4ba93aafc`
Grouped report: `Docs/researches/groups/group-000647-5ba4ba93aafc_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_pack.s`
Purpose: Verifies `PACK`, which combines selected 16-bit halves from two operands into a new 32-bit register. Important symbols: `PACK( Ra.<half> , Rb.<half> )` expressed indirectly by passing `.L` or `.H` values, with a large cross-product of source combinations. Dependencies/integration: exercises halfword packing/multiplexing logic used by the DSP shift/permute unit. Risks/study notes: this is effectively a truth table for pack lane ordering; the dense repetition is intentional and valuable for checking endianness-sensitive implementations.
