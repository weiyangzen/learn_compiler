# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vaddwev-2.c

## Purpose
This file is the unsigned companion to `lsx-vaddwev-1.c`, validating widening-even-lane additions that use zero extension instead of sign extension.

## Important APIs/data structures
The runtime structure matches the other LSX semantic tests: `__m128i` vectors populated via 64-bit alias stores and checked with `ASSERTEQ_64`. The active intrinsics are `__lsx_vaddwev_h_bu`, `__lsx_vaddwev_w_hu`, `__lsx_vaddwev_d_wu`, and `__lsx_vaddwev_q_du`.

## Control flow
`main` iterates through a long fixed set of unsigned cases. For each block it writes inputs and expected widened outputs, invokes one unsigned `vaddwev` intrinsic, and asserts equality. The chosen constants emphasize zero-extension behavior, unsigned carries, and preservation of only even-indexed source lanes in the widening step.

## Dependencies
Dependencies are the LSX intrinsic header, runtime LSX execution, and the shared correctness-check macros. Correct GCC lowering for unsigned widening forms is essential because these operations differ semantically from the signed file despite similar shapes.

## Integration points
Together with `lsx-vaddwev-1.c`, this file gives semantic coverage for both signed and unsigned widening-even add opcodes that the larger builtin smoke test only checks textually. It validates lane selection, unsigned widening, arithmetic, and final packing.

## Risks
The same maintainability tradeoff applies here: dense hex constants make the cases compact but opaque. The test exercises many representative patterns but is still a sampled runtime suite rather than a formal exhaustive validation.

## Test/build signals
The file passes when it compiles and every `ASSERTEQ_64` call succeeds for the unsigned widening-even add intrinsics. Failures identify regressions in zero extension, even-lane extraction, or widened result composition.
