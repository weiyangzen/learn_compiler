# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvslei-2.c

## Purpose
This source validates the unsigned immediate-form less-than-or-equal LASX intrinsics. It checks that unsigned lanes compare correctly against embedded immediate constants for byte, halfword, word, and doubleword widths.

## Important APIs and data structures
- `__lasx_xvslei_bu`, `__lasx_xvslei_hu`, `__lasx_xvslei_wu`, `__lasx_xvslei_du`: unsigned immediate compare intrinsics.
- `__m256i`: container for input vectors, outputs, and expected masks.
- `ASSERTEQ_64(__LINE__, expected, actual)`: used after every intrinsic call.

Immediates are written mostly in hexadecimal form such as `0x1f`, `0x18`, and `0x11`, which makes the file look closer to instruction-encoding-oriented tests than purely semantic examples.

## Control flow
The file follows the standard one-function, one-case-after-another testsuite pattern:
- encode input lanes in `__m256i_op0`;
- encode the expected mask result;
- call one unsigned immediate compare intrinsic with a literal constant;
- compare using `ASSERTEQ_64`.

The active sequence is grouped by variant:
- `bu` cases first;
- then `hu`;
- then `wu`;
- then `du`.

Unlike the signed immediate file, this one does not use negative literals; its focus is on unsigned threshold behavior across lane widths.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- GCC testsuite `dg-options` for LASX-enabled compilation

The usual unused template locals are present here too.

## Integration points
This file is the unsigned immediate compare portion of the LASX testsuite. It helps verify:
- the unsigned intrinsic entry points compile;
- immediate constants are wired into code generation correctly;
- result masks preserve unsigned comparison semantics on high-bit-set lanes.

Together with `lasx-xvslei-1.c`, it covers both signedness families of the immediate compare instructions.

## Risks
- Immediate range and architectural encoding constraints are not explained in the file, only sampled through chosen literals.
- Because many constants are hex-coded, human review requires extra decoding to see lane intent.
- It is easy to misread this as redundant with the signed immediate file, but several cases specifically depend on unsigned interpretation.
- The file validates output values only, not exact emitted instructions.

## Test/build signals
- Positive signal: all unsigned immediate width variants are covered.
- Positive signal: the chosen data includes high-bit-set values that separate unsigned from signed behavior.
- Build signal: `-mlasx` confirms this is a target-gated intrinsic test.
- Runtime signal: each case ends in `ASSERTEQ_64`, and the process returns `0` only if all masks match.
