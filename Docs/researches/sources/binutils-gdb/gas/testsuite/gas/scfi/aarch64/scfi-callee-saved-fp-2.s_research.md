# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-callee-saved-fp-2.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-callee-saved-fp-2.s`
Purpose: same as previous, but with `q8..q15` full SIMD registers. Symbols/config: larger frame size and corresponding `.cfi_offset` values. Dependencies/integration: SCFI must treat Q-register saves/restores correctly. Risks/study: useful width variant.
