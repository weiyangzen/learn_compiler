# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvbitrev.c

## Purpose
This program checks LASX variable-index bit-reverse intrinsics, where a per-element bit selected by another vector operand is toggled. Its role is to verify GCC's handling of `xvbitrev.*` builtins across element widths.

## Important APIs/data structures
- `__lasx_xvbitrev_b`, `__lasx_xvbitrev_h`, `__lasx_xvbitrev_w`, `__lasx_xvbitrev_d`
- `__m256i` vectors for inputs, selectors, outputs, and expected results
- `ASSERTEQ_64(__LINE__, expected, actual)` from the shared SIMD correctness harness
- The selector vector `__m256i_op1`, which carries the lane-local bit indices to toggle

## Control flow
`main` is entirely linear. Each test block writes raw 64-bit lane values into `__m256i_op0` and `__m256i_op1`, computes the expected toggled pattern manually in `__m256i_result`, executes one intrinsic call, and compares the outcome. There are 42 assertions, including cases with zero operands, all-ones selectors, repeated patterns, and mixed selector distributions to confirm per-element index interpretation for each width.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- GCC/DejaGnu LoongArch LASX target-test environment

## Integration points
The test feeds into the GCC target regression suite and exercises the full path from intrinsic parsing through RTL expansion to machine instruction selection for LASX bit-toggle operations. Because the second operand is vector-valued, it also probes how the backend interprets bit positions extracted from each lane width.

## Risks
- The expected results are handwritten hex literals, so maintenance errors are possible when extending cases.
- No loop-driven oracle recomputes the semantics, meaning the test's authority depends on the correctness of those constants.
- Backend issues that manifest only under optimization interactions beyond this compile mode may not be exposed.

## Test/build signals
- Build signal: success requires LASX intrinsic availability and LoongArch LASX codegen support.
- Runtime/pass signal: 42 `ASSERTEQ_64` checks validate the toggled vectors.
- Coverage signal: this file complements the immediate-form toggle coverage in `lasx-xvbitrevi.c` by specifically stressing register-sourced indices.
