# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_lhh.s

Source group: `group-000647-5ba4ba93aafc`
Grouped report: `Docs/researches/groups/group-000647-5ba4ba93aafc_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_lhh.s`
Purpose: Packed/vector halfword logical shift test using `LSHIFT ... (V)`. Important symbols: per-half vector shifts with counts from `R?.L`, spanning positive, zero, and negative counts, and repeated chain-based transformations. Dependencies/integration: vector companion to scalar and half-lane `LSHIFT` suites, ensuring the simulator’s packed execution path is covered. Risks/study notes: unlike many other files, several early blocks do not immediately check outputs, so the final checked block is not a complete per-block oracle; the file is weaker as isolated documentation.
