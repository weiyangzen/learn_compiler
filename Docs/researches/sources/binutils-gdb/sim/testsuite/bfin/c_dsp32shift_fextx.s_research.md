# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_fextx.s

Source group: `group-000647-5ba4ba93aafc`
Grouped report: `Docs/researches/groups/group-000647-5ba4ba93aafc_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_fextx.s`
Purpose: Companion bitfield extraction test for `EXTRACT`, with both zero-extend `(Z)` and sign-extend `(X)` forms. Important symbols: `EXTRACT( Ra, Rb.L ) (Z/X)` and inputs designed so extracted bits can be distinguished from sign-extension artifacts. Dependencies/integration: paired with `fdepx` to cover both field insertion and extraction semantics in the simulator. Risks/study notes: sign-extension cases intentionally produce `0xffffffff`, making this a strong check that the implementation respects signed extraction width.
