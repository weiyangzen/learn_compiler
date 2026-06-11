# Research: sources/binutils-gdb/sim/testsuite/bfin/vec-abs-2.S

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/vec-abs-2.S`
Vector absolute-value flag test for `ABS R0 (V)` with low lane `0x8000`, expecting saturating result `0x7fff` and a specific ASTAT pattern: `_AZ|_V|_V_COPY|_VS` set, `_AN` clear, other listed bits unchanged. It depends on constants from `test.h`; this is primarily a status-flag oracle, so ASTAT modeling bugs are the main target.
