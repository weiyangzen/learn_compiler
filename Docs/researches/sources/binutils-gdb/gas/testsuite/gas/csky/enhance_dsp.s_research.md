# Research: sources/binutils-gdb/gas/testsuite/gas/csky/enhance_dsp.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/csky/enhance_dsp.s`
Purpose: large enhanced-DSP corpus covering block loops (`bloop`), postindexed loads/stores, packed arithmetic/comparisons, clip/pack/extract/narrow ops, SIMD shifts, multiply-accumulate families, and lane duplication. Labels `.loop_start/.loop_end` define block-loop operands. Risk/study: very broad extension-suffix coverage; parser bugs here are often suffix-dispatch issues.
