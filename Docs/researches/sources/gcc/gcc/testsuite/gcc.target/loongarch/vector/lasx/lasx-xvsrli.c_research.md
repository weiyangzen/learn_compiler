# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvsrli.c

## Purpose
This test checks immediate-form logical right shift intrinsics for LASX. It uses literal shift amounts embedded in the call sites and verifies exact zero-filled results for multiple lane widths.

## Important APIs/Data Structures
- `__m256i`: main data type for all meaningful cases.
- `__lasx_xvsrli_b`, `__lasx_xvsrli_h`, `__lasx_xvsrli_w`, `__lasx_xvsrli_d`: immediate logical right shift intrinsics.
- `ASSERTEQ_64(__LINE__, expected, actual)`.

## Control Flow
The program follows the same repeated harness shape as neighboring files:
1. Write input vector lanes.
2. Write expected output lanes.
3. Call an `xvsrli_*` intrinsic with a literal immediate.
4. Compare with `ASSERTEQ_64`.

The immediates span small values, width-scale values, and larger constants, which gives the file two jobs at once: validate logical shift semantics and validate immediate handling. Some cases show direct preservation when the shift is zero, while others show narrow remaining low bits after larger shifts.

## Dependencies
- DejaGNU compile flags: `-mlasx -w -fno-strict-aliasing`.
- `../simd_correctness_check.h`.
- `<lasxintrin.h>`.

## Integration Points
This file is the immediate logical-shift counterpart to `lasx-xvsrl.c`, and the logical counterpart to `lasx-xvsrari.c`. The pairing makes it easier for the GCC LASX testsuite to isolate whether a regression is tied to logical vs. arithmetic semantics or to immediate vs. vector count operand forms.

## Risks
- Since expected values are manually encoded, one mistaken hexadecimal nibble could invalidate a case without any internal explanation.
- Very large immediates are only interpretable through observed expected values; reviewers must already know or infer the operand-width rule.
- The file’s broad but finite set of immediates does not amount to exhaustive enumeration.
- Unused local variables are present here too and are hidden by `-w`.

## Test/Build Signals
- Build success proves recognition of immediate logical right shift intrinsics under LASX.
- Runtime pass/fail behavior is strong because each assertion checks the full 256-bit result exactly.
- Source-line-linked assertion failures provide a direct signal for which width and immediate pairing regressed.
