# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-sme-core.c

Source group: `group-000367-ff05732dcf14`
Grouped report: `Docs/researches/groups/group-000367-ff05732dcf14_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/aarch64-sme-core.c`
Purpose: large state-generator for AArch64 SME/SVE/FPSIMD/ZA/ZT0/TPIDR2 corefile testing across many VL/SVL/state combinations. Important symbols: feature/`prctl` constants, state toggles `enable_za/disable_za/enable_sm/disable_sm`, initializers for FPSIMD/ZA/ZT/SVE/TPIDR2, VL/SVL getters/setters, `enable_states`, test-id mappers, and crash-on-null in `main`; dependencies are Linux AArch64 SVE/SME auxv/prctl ABI and many raw instruction encodings. Integration/risk/study: this is the most ABI-heavy fixture in the set and exists to serialize rich architectural state into core files; main risks are hardware/kernel feature variance, raw instruction encoding dependence, and combinatorial state-space complexity.
