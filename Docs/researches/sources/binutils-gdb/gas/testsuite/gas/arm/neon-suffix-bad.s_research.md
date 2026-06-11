# Research: sources/binutils-gdb/gas/testsuite/gas/arm/neon-suffix-bad.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/neon-suffix-bad.s`
Reject-list for bad suffix parsing on scalar ARM/VFP/Neon instructions, including malformed `bf16` suffix spellings under ARMv8.6-A SIMD. It is a parser robustness file: bad tokens, spacing, and numeric suffix corruption must be rejected cleanly.
