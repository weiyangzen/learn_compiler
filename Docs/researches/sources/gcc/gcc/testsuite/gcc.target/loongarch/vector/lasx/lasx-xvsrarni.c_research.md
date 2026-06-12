# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvsrarni.c

## Purpose
This file covers the immediate-count narrowing arithmetic right shift with rounding intrinsics. It combines the two dimensions split across neighboring files: immediate shift counts and narrowing destination widths.

## Important APIs/Data Structures
- `__m256i`: active vector type for all value-based checks.
- `__lasx_xvsrarni_b_h`, `__lasx_xvsrarni_h_w`, `__lasx_xvsrarni_w_d`, `__lasx_xvsrarni_d_q`: immediate narrowing arithmetic-right-shift-with-rounding intrinsics, including the widest `d_q` form present only in the narrowing-immediate files.
- `ASSERTEQ_64(__LINE__, expected, actual)`.
- `__lasx_xvpickve2gr_wu(__m256i_op0, 0x4)`: a scalar extraction intrinsic used once near the end of the file, indicating at least one side check or leftover probe beyond the main shift family.

## Control Flow
`main` is a sequence of independent test blocks. Each block sets vector inputs and expected outputs, calls one `xvsrarni_*` intrinsic with a literal immediate, then validates the result. The file exercises a wide spread of immediates, including zero, moderate values, and very large-looking constants like `0x7f` and `0x50`, which suggests intentional probing of width-dependent immediate handling.

Compared with the non-immediate narrowing file, this source adds explicit coverage for `d_q` cases. The expected result vectors also encode packing order after narrowing, so control flow stays simple while semantic density remains high.

## Dependencies
- DejaGNU options: `-mlasx -w -fno-strict-aliasing`.
- `../simd_correctness_check.h`.
- `<lasxintrin.h>`.

## Integration Points
This file is the most feature-dense member of the local shift-right-with-rounding group because it exercises immediate, rounding, arithmetic sign behavior, and narrowing in the same test. It complements:
- `lasx-xvsrarn.c` for narrowing without immediates.
- `lasx-xvsrari.c` for immediate rounding shifts without narrowing.

## Risks
- The single `__lasx_xvpickve2gr_wu` call is not validated by an assertion in the visible pattern, so it may be a probe, dead code remnant, or a weak coverage point compared with the rest of the file.
- `d_q` semantics are especially opaque from the raw constants, making accidental expectation drift hard to audit.
- Large immediate values likely depend on the compiler and ISA treating only a subset of bits as meaningful; if that masking rule changes or is misunderstood, the test may become hard to interpret.
- Like the related files, it declares many unused scalar and vector temporaries and relies on global warning suppression.

## Test/Build Signals
- Compilation demonstrates parser and builtin support for the full immediate narrowing family, including `d_q`.
- Runtime assertion success signals correct handling of immediate count interpretation, arithmetic sign extension, rounding, and narrowed lane placement.
- The file provides broad regression sensitivity because each failure maps to a specific width pair and immediate constant through source-line assertions.
