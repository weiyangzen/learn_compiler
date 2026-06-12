# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvssub-1.c

## Purpose
This file is a runtime correctness test for signed LASX saturating subtraction across byte, halfword, word, and doubleword lane widths. Its job is to lock in the backend behavior of `xvssub` intrinsics for signed arithmetic, especially at underflow and boundary cases where plain subtraction and saturating subtraction diverge.

## Important APIs/Data Structures
- `__lasx_xvssub_b`, `__lasx_xvssub_h`, `__lasx_xvssub_w`, `__lasx_xvssub_d`: signed saturating subtract intrinsics.
- `__m256i`: operand, expected, and output vector storage.
- `ASSERTEQ_64`: shared test oracle for vector equality.
- `dg-options` with `-mlasx -w -fno-strict-aliasing`: required to compile the intrinsic-heavy test source.

## Control Flow
`main()` is a straight-line list of manually authored cases. Each block writes operands and expected output, executes one `xvssub` variant, and asserts exact equality. There are 27 assertions total, grouped by element width:
- 5 byte-lane cases
- 7 halfword-lane cases
- 7 word-lane cases
- 8 doubleword-lane cases

The cases cover zeros, equal operands, subtracting from zero, mixed positive/negative-looking patterns, and saturation edges such as byte/halfword minimum values or wide negative results clamped to signed limits.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- GCC testsuite `dg-options` handling

## Integration Points
- Serves as the signed counterpart to `lasx-xvssub-2.c`, which covers unsigned forms.
- Fits the standard GCC target-test pattern for runtime intrinsic validation on LoongArch LASX.
- Uses the same assertion harness as other LASX regression files, so failures roll up consistently in testsuite output.

## Risks
- The file is narrower than some neighboring tests and uses only a few patterns per intrinsic, so subtle signed-saturation bugs outside these examples could survive.
- It validates semantics at runtime but does not verify exact instruction mnemonics in the assembler.
- Unused local variables and floating-point vector declarations are harmless in the testsuite but create noise for human readers.

## Test/Build Signals
- Build signal: compile with LASX support enabled.
- Runtime signal: all 27 vector equality checks must pass.
- Breadth signal: every signed lane width from byte through doubleword is covered, so the file is a compact but representative signed-saturation regression test.
