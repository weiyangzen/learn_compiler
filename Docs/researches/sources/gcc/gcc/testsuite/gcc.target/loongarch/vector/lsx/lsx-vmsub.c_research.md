# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vmsub.c

## Purpose
Exercises vector multiply-subtract intrinsics across byte, halfword, word, and doubleword element widths. The test confirms that `op0 - op1*op2` style semantics are implemented correctly for zero cases, identity-like cases, negative operands, wraparound-sensitive values, and mixed-width lane contents.

## Important APIs/Data Structures
- `__lsx_vmsub_b`, `__lsx_vmsub_h`, `__lsx_vmsub_w`, `__lsx_vmsub_d`
- `__lsx_vpickve2gr_wu`: one scalar extraction used incidentally after an early case
- `__m128i` input/output vectors and expected results
- `ASSERTEQ_64` from the shared harness

## Control Flow
`main()` is a long straight-line catalog of operand triples. Each block writes `op0`, `op1`, `op2`, writes the expected post-subtraction vector, invokes the width-specific `vmsub` intrinsic, and asserts. The file alternates between widths rather than fully separating them, which suggests it evolved as a regression bank of interesting failing patterns.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- DejaGnu compile options enabling LSX and disabling strict-aliasing assumptions

## Integration Points
This is part of GCC’s LSX intrinsic execution tests. It validates both compiler intrinsic mapping and runtime arithmetic behavior, and complements simpler multiply-only tests such as `lsx-vmul.c`.

## Risks
- The semantic intent of `vmsub` is inferred entirely from expected values; if the intrinsic specification changed, the test would need careful re-audit.
- The large case count improves breadth but makes it harder to see missing categories like saturation or explicit overflow documentation.
- Alias-based vector initialization is nonportable outside this testsuite environment.

## Test/Build Signals
- Requires LSX-capable compilation and execution.
- Assertion failures are line-localized, which is important because the file contains many densely packed regression cases.
