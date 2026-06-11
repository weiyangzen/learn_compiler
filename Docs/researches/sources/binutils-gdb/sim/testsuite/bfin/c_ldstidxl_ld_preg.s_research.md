# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldstidxl_ld_preg.s

Source group: `group-000650-e294890a4f34`
Grouped report: `Docs/researches/groups/group-000650-e294890a4f34_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstidxl_ld_preg.s`
Purpose: indexed 32-bit loads into pointer registers, including `SP` and `FP`. Important symbols: repeated restoration of `P3`/`SP` through `I0/I2`, targeted reloads of bases between groups, and `CHECKREG` applied to pointer registers after loads from `P1`, `P2`, `P3`, `P4`, `P5`, `SP`, and `FP`. Integration role: ensures the simulator handles pointer-register destinations the same as data-register destinations for indexed dword loads. Risks/study notes: because loaded values are arbitrary 32-bit patterns, this also probes whether pointer registers are treated as plain 32-bit containers in the simulator rather than being sanitized.
