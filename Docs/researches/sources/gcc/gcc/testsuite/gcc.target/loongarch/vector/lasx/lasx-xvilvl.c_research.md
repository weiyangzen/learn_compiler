# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvilvl.c

## Purpose
This runtime LASX test covers the lower-half interleave family. It verifies that `__lasx_xvilvl_b`, `__lasx_xvilvl_h`, `__lasx_xvilvl_w`, and `__lasx_xvilvl_d` preserve the intended low-half lane ordering across a large set of literal vector combinations.

## Important APIs/Data Structures
- `__m256i` is the working vector container for both operands, expected outputs, and produced outputs.
- The tested intrinsics are `__lasx_xvilvl_b`, `__lasx_xvilvl_h`, `__lasx_xvilvl_w`, and `__lasx_xvilvl_d`.
- `ASSERTEQ_64` is the single correctness mechanism.
- Several declared vector and scalar variables are unused template residue; the meaningful state lives in the raw `__m256i` lane images.

## Control Flow
- `main` consists of many sequential cases and no control-flow complexity.
- Each case initializes `op0`, `op1`, and `result`, invokes one `xvilvl_*` intrinsic, and immediately checks the output.
- Width coverage is broad, with byte and doubleword forms appearing repeatedly to stress low-half lane placement under different bit patterns.
- The file ends with more lower-half word and doubleword checks, then `return 0`.

## Dependencies
- DejaGnu flags: `-mlasx -w -fno-strict-aliasing`.
- `<lasxintrin.h>` for intrinsic declarations.
- `../simd_correctness_check.h` for runtime assertions.
- LASX runtime support.

## Integration Points
- This is the lower-half partner to `lasx-xvilvh.c`, so together the two files guard the full interleave-high/interleave-low builtin surface.
- It checks direct intrinsic semantics rather than optimizer recognition, making it a pure backend and runtime builtin contract test.
- The file matches the standard GCC LoongArch vector test template, which keeps failures consistent with adjacent tests.

## Risks
- Exact semantics are inferred from hand-coded expected vectors rather than documented in helper logic.
- The test does not explore invalid immediates or malformed inputs because these intrinsics take only vector operands and valid runtime values.
- Instruction selection quality is outside scope; only result bits are checked.

## Test/Build Signals
- Passing means all `ASSERTEQ_64` comparisons succeed and `main` returns `0`.
- The case mix includes zeros, all-ones, negative-looking packed values, and repeated constants, which makes low-half lane regressions easy to catch.
- There are no assembler scan directives; runtime correctness is the only signal.
