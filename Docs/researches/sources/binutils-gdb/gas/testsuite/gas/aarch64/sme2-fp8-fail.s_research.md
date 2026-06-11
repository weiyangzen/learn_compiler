# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-fp8-fail.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-fp8-fail.s`
Macro-driven negative test suite for SME2 FP8 conversion and `fscale` instructions. Macros `cvt_pat1`, `cvt_pat2`, `cvt_pat3`, `fscale_single`, and `fscale_multi` systematically vary source/destination widths, tuple alignment, and group tying so the assembler should reject the malformed variants. Study note: this file is especially valuable because the macros expose the conceptual rules behind FP8 tuple conversions without needing many separate files.
