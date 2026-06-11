# Research: sources/binutils-gdb/sim/testsuite/aarch64/ldn_multiple.s

Source group: `group-000642-84c5dd1d7721`
Grouped report: `Docs/researches/groups/group-000642-84c5dd1d7721_research.md`

## `sources/binutils-gdb/sim/testsuite/aarch64/ldn_multiple.s`
Purpose: tests AArch64 structure load-multiple instructions `ld1`, `ld2`, `ld3`, `ld4` with several arrangement forms and post-index modes.

Important symbols/configuration:
- One 32-byte input buffer.
- Exercises:
  - no offset
  - post-index immediate
  - post-index register
- Uses `addv` totals from destination vectors as compact expected-value checks.

Dependencies:
- Requires correct deinterleaving/structure-load semantics and base-register updates.

Integration role:
- Broad vector memory-format regression for AArch64 SIMD loads.

Risks:
- Sum-based validation can hide lane-order defects.
- Does not directly assert updated base register values.

Study notes:
- Covers both arrangement width changes and structure count changes, which are common decode/execute bug areas.
