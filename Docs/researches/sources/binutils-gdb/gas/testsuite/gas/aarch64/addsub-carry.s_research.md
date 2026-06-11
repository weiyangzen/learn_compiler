# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/addsub-carry.s

Source group: `group-000212-04154dd0147c`
Grouped report: `Docs/researches/groups/group-000212-04154dd0147c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/addsub-carry.s`
- Purpose: positive assembly test for AArch64 carry-propagating add/sub aliases: `adc`, `adcs`, `sbc`, `sbcs`, `ngc`, `ngcs`.
- Important symbols/configuration: plain instruction matrix over `w`/`x` widths and `zr` operands; no macros.
- Dependencies: AArch64 parser/encoder for add-subtract-with-carry instructions and aliases.
- Integration role: verifies accepted operand combinations, especially zero-register placements and unary negated-carry aliases.
- Risks: no negative cases or expected-output annotations in this file; coverage is syntax/encoding acceptance only.
- Study notes: useful as a minimal operand-space smoke test.
