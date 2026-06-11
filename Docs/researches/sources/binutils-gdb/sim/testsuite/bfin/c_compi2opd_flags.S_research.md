# Research: sources/binutils-gdb/sim/testsuite/bfin/c_compi2opd_flags.S

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_compi2opd_flags.S`
Purpose: exhaustive DREG `+= imm7` flag-behavior regression for `AZ`, `AN`, `AC0`, and overflow bits on `R0`-`R7`. Symbols/config: uses `test.h` masks like `_AZ`, `_AN`, `_AC0`, `_V`, `_V_COPY`, `_VS`, and carefully selected seeds such as `0xffffffff`, `0x7fffffff`, and `0x80000000`. Dependencies/integration: this is a primary oracle for ASTAT behavior of immediate add, not just value computation. Risks/study notes: exact flag combinations are the whole point; any simulator optimization that collapses flags incorrectly will show here.
