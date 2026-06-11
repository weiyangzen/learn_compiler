# Research: sources/binutils-gdb/sim/testsuite/mips/r2-fpu.s

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/mips/r2-fpu.s`
- Purpose/config: single MIPS32r2/MIPS64r2 FPU regression assembled for EABI and linked at `0x80010000`; expects `pass`. It checks that `0/0` in single precision yields the pre-R6 quiet-NaN payload `0x7fbfffff`.
- Key symbols/deps/integration/risks: depends on `testutils.inc` for `setup`, `writemsg`, `fail`, `pass`; `DIAG` is the test entry. Coverage is intentionally narrow (`#TODO: More tests?`), so this is mainly a simulator/ISA-format sanity check for qNaN encoding, not broader FPU behavior.
