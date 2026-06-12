# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvnori.c

## Purpose
This file validates the immediate-form byte-wise vector NOR intrinsic, ensuring GCC correctly folds an 8-bit immediate into all byte lanes and computes `~(op | imm)` element-wise.

## Important APIs/Data Structures
- `__lasx_xvnori_b`: immediate byte NOR intrinsic under test.
- `__m256i`: packed storage for source and expected vectors.
- `ASSERTEQ_64`: runtime oracle checker.
- Immediate constants such as `0x3a`, `0x44`, `0xf7`, and `0xd5`: these are central because the file is testing immediate encoding and broadcast semantics as much as logical behavior.

## Control Flow
Each case:
1. Seeds one source vector.
2. Seeds the expected result vector that reflects NOR with a repeated immediate byte.
3. Calls `__lasx_xvnori_b(op0, imm)`.
4. Checks the result.

Many cases use all-zero or all-one vectors so the expected output directly exposes whether the immediate was broadcast and inverted correctly.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- `-mlasx -w -fno-strict-aliasing`

## Integration Points
- Covers the immediate logical-op path, which is distinct from register-register vector NOR and exercises a different builtin signature.
- Helps GCC validate immediate handling in LASX intrinsic lowering, not just raw logical execution.
- Sits next to `xvori` and register-based logical tests to provide family coverage across immediate and non-immediate forms.

## Risks
- The test proves runtime semantics but does not verify that the immediate fits the expected encoding form in assembly.
- Because expected vectors are manually precomputed, maintenance errors can masquerade as compiler bugs.
- Coverage is focused on immediate broadcast behavior and representative source patterns rather than exhaustive logical combinations.

## Test/Build Signals
- Must compile with LASX enabled.
- Success returns `0` with no text output.
- Mismatches are reported by `ASSERTEQ_64` with the source line and chunk values before abort.
