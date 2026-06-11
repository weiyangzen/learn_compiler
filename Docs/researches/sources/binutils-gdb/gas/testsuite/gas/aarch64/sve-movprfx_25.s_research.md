# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_25.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_25.s`
Purpose: tests CPY/FM0V special handling after MOVPRFX, including predicate width quirks and architectural register aliasing. Valid cases cover immediate, scalar, and SIMD&FP sources; invalid cases cover predicate mismatch, zeroing predicate, and use of `d1` when `z1.d` is the prefixed destination. Risk: alias-heavy instructions are easy places for assembler legality checks to drift.
