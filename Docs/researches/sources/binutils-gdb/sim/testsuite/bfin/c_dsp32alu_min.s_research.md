# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_min.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_min.s`
Purpose: whole-register signed `MIN` counterpart to `max.s`, again across many sign patterns and chained uses. Symbols/config: pure `MIN` operations with explicit result checks. Dependencies/integration: baseline signed minimum regression. Risks/study notes: pair with `MAX` files to confirm operand ordering and signedness assumptions.
