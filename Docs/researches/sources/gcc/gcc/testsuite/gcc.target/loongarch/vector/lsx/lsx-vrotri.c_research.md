# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vrotri.c

## Purpose
This file tests immediate rotate-right intrinsics for LSX. It ensures GCC handles encoded rotate counts correctly for byte, halfword, word, and doubleword lane sizes and respects count masking rules.

## Important APIs/data structures
- `__m128i` is the core vector type under test.
- `__lsx_vrotri_b`, `h`, `w`, and `d` are the main APIs.
- `ASSERTEQ_64` validates vector outputs.
- One incidental `__lsx_vpickve2gr_wu` call appears between cases without a paired assertion.

## Control flow
The file uses a flat succession of test blocks. Each block initializes one vector operand, invokes a `vrotri` intrinsic with a literal immediate count, and compares the result to a precomputed expected vector. The cases cover zero rotates, high rotate counts, full-width minus one counts, and mixed payloads that expose whether the operation is a rotate rather than a shift.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- DejaGNU options enabling LSX and suppressing aliasing issues

## Integration points
This file complements the variable-count rotate test by exercising the immediate-argument path, which matters for builtin argument encoding and instruction selection. It shares the same harness and vector literal style as the rest of the LSX tests.

## Risks
- The file assumes specific count-masking behavior for immediates; the test data validates that behavior indirectly but does not explain it.
- The stray scalar extraction call is unverified and likely boilerplate residue.
- No compile-fail checks exist for invalid immediate ranges.

## Test/build signals
- Positive signal: broad rotate-count coverage across all element widths.
- Positive signal: includes identity cases like rotate by zero as well as wraparound-heavy cases.
- Gap: only runtime value equality is tested, not the exact code sequence emitted.
