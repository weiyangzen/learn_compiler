# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/illegal-fp16-nofp.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/illegal-fp16-nofp.s`
Feature-gating negative test for `-march=armv8.2-a+fp16+nofp`, ensuring both FP and SIMD/FP16 instructions are rejected while scalar integer `neg` is not the point of failure. It exercises extension disabling precedence.
