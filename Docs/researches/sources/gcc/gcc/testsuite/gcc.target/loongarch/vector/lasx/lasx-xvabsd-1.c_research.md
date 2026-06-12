# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvabsd-1.c

## Purpose
This runtime correctness test validates signed LASX absolute-difference intrinsics across byte, halfword, word, and doubleword element sizes.

## Important APIs/Data Structures
- Includes `../simd_correctness_check.h` for `ASSERTEQ_64`.
- Includes `<lasxintrin.h>` for LASX intrinsic declarations.
- Uses `__m256i`, `__m256`, and `__m256d` local variables, though the active checks are on integer vectors.
- Intrinsics exercised: `__lasx_xvabsd_b`, `__lasx_xvabsd_h`, `__lasx_xvabsd_w`, `__lasx_xvabsd_d`.

## Control Flow
`main()` is a linear sequence of hand-authored test cases:
1. Fill operand vectors and expected result vectors by writing 64-bit chunks through casts.
2. Invoke one `xvabsd` intrinsic.
3. Compare actual and expected vectors with `ASSERTEQ_64`.
4. Repeat for many corner cases and data patterns, then return `0`.
The file contains 31 equality assertions split across four signed element widths.

## Dependencies
- LASX runtime/intrinsic support.
- `simd_correctness_check.h` assertion helpers.
- `-mlasx -w -fno-strict-aliasing` to tolerate the aliasing-heavy test style.

## Integration Points
- Tests the intrinsic API end to end: header declaration, builtin lowering, execution, and result comparison.
- Complements compile-only mnemonic tests by covering actual data semantics.

## Risks
- The test uses type punning through pointer casts; it depends on the supplied `-fno-strict-aliasing`.
- Unused local scalar variables indicate the file likely came from a generated template, so maintainers must avoid assuming every declaration matters.

## Test/Build Signals
- Runtime pass/fail is driven by `ASSERTEQ_64`; any mismatch should abort or report failure through the helper.
- Coverage signals from the file content: 14 byte tests, 6 halfword tests, 9 word tests, and 2 doubleword tests.
