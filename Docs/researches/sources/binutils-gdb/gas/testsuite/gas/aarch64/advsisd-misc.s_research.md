# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/advsisd-misc.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsisd-misc.s`
Small macro-based acceptance test for scalar AdvSIMD misc unary ops: `abs`/`neg` for `d` plus saturating `sqabs`/`sqneg` for `b/h/s/d`. The `asisd` macro centralizes operand formatting and emphasizes scalar register-field encoding; integration is narrow but useful for distinguishing scalar-SIMD forms from vector ones, with low risk beyond intentionally minimal scope.
