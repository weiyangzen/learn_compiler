# Research: sources/binutils-gdb/sim/testsuite/h8300/shlr.s

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/shlr.s`
- Purpose: broad regression for logical right shift (`shlr`) across byte/word/long sizes, with register and H8SX memory-destination/addressing-mode variants, plus H8SX 5-bit immediate forms.
- Important symbols/configuration: `byte_dest`, `word_dest`, `long_dest` back memory tests; H8SX-only cases include `#4`, `#8`, `#16`, register-count, and immediate-width syntax like `#15:5`/`#31:5`.
- Dependencies/integration: depends on [`testutils.inc`](sources/binutils-gdb/sim/testsuite/h8300/testutils.inc); commented opcode words make this useful for assembler encoding validation as well as simulator semantic checks.
- Risks: very repetitive file, so maintenance errors are easy; some sections repeat the same register check index twice. Because memory contents are mutated in place, local reset correctness matters.
- Study notes: contrasts cleanly with `shar.s`: logical right shift clears sign-extension behavior, so `N` usually clears except when enough left-over high bits remain zero/nonzero after larger-width shifts.
