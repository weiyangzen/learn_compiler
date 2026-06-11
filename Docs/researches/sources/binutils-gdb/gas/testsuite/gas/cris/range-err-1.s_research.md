# Research: sources/binutils-gdb/gas/testsuite/gas/cris/range-err-1.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/range-err-1.s`
Purpose: comprehensive negative range test for CRIS immediates across `moveq`, `addq/subq`, `break`, `movs/movu`, and sized arithmetic. It uses symbolic large constants (`two701867`, `const_int_m32`, `three2767`) so both literal parsing and expression evaluation feed the range checker. Risk/study: multiple `xfail` annotations document historical inconsistencies on sign/width handling.
