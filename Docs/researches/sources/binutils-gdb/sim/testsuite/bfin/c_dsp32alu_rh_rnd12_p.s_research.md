# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rh_rnd12_p.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rh_rnd12_p.s`
- Purpose/integration: ISA regression for Blackfin `dsp32alu` half-register add-with-rounding, specifically writes to `R?.H` using `(RND12)` and positive/add cases; it sits at simulator conformance level, not application logic. The file resets `ASTAT`, seeds all `R0`-`R7`, then checks saturation-style results like `0x7FFF`/`0x8000` in the high half while preserving low halves.
- Notables/risks/study notes: Depends on `# mach: bfin` and `testutils.inc` macros (`start`, `imm32`, `CHECKREG`, `pass`). Several blocks intentionally reuse the just-written destination as later source context, so failures can indicate either rounding semantics or write-after-write handling; duplicated `CHECKREG` lines suggest explicit regression locking rather than minimal coverage.
