# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vslti-2.c

## Purpose
This testcase validates the unsigned LSX vector set-less-than-immediate intrinsics. It covers byte, halfword, word, and doubleword unsigned comparisons using `__lsx_vslti_bu`, `__lsx_vslti_hu`, `__lsx_vslti_wu`, and `__lsx_vslti_du`, ensuring that zero-extension semantics are used when deciding whether each lane should become an all-ones mask or zero.

## Important APIs/data structures
- `__m128i`: vector storage for inputs and expected outputs.
- `__lsx_vslti_bu`, `__lsx_vslti_hu`, `__lsx_vslti_wu`, `__lsx_vslti_du`: unsigned compare-immediate LSX intrinsics.
- `ASSERTEQ_64(__LINE__, expected, actual)`: comparison macro used after every intrinsic call.
- The file uses 64-bit stores into each half of the vector so exact bit patterns can be expressed compactly.

## Control flow
`main` runs as a straight-line script of independent cases. Each block initializes `op0` and `result`, invokes one unsigned compare-immediate intrinsic, and checks the output immediately. The cases emphasize unsigned corner conditions: zero compared to nonzero immediates, values that would be negative if interpreted as signed, small immediate cutoffs, and mixed-lane patterns that prove byte/halfword/word boundaries are honored correctly.

## Dependencies
- `../simd_correctness_check.h` for the equality assertion machinery.
- `<lsxintrin.h>` for intrinsic declarations.
- Dejagnu compile options `-mlsx -w -fno-strict-aliasing`, which are needed both for LSX enablement and for the aliasing-heavy initialization style.

## Integration points
The file plugs into the GCC LoongArch testsuite as runtime validation for unsigned compare-immediate builtin lowering. It exercises the path from C intrinsic declaration through builtin expansion to LSX code generation. Because the expected vectors are encoded as masks, it also verifies the ABI-visible result shape that downstream code would consume from these compare intrinsics.

## Risks
- The file’s intent depends on readers noticing the `u` suffix on the intrinsic names; otherwise some expectations can look inconsistent with signed arithmetic.
- Like similar tests in this directory, it hand-encodes expected masks, so maintenance errors can come from the test data rather than the compiler.
- It assumes the local vector layout matches the way 64-bit halves are written; if ported mechanically to a different vector model, the constants would need review.
- Only immediate values chosen by the test author are covered, so gaps remain for untested unsigned thresholds.

## Test/build signals
- Positive signal: clean compilation under `-mlsx` shows the unsigned compare-immediate builtins are recognized.
- Positive signal: absence of `ASSERTEQ_64` failures indicates runtime semantics match the encoded unsigned expectations.
- Negative signal: assertion failures isolate regression points to a specific compare width and constant.
- Coverage signal: the file distributes cases across all four unsigned widths, with the heaviest emphasis on byte, word, and doubleword forms.
