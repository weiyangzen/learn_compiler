# Research: sources/binutils-gdb/gas/testsuite/gas/arm/simd_by_scalar_low_regbank.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/simd_by_scalar_low_regbank.s`
Macro-driven NEON-by-scalar coverage for `vmul`, `vmla`, and `vmls` using `d` and `q` destinations with scalar lane references like `dN[idx]`. The comments capture the real constraints under test: scalar source register bank restrictions and lane-index range limits; risk is incorrect operand validation for low-register-bank rules.
