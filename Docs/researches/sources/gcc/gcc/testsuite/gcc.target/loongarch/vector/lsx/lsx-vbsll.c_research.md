# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vbsll.c

## Purpose
This runtime test validates `__lsx_vbsll_v`, the LSX byte-shift-left operation on a full 128-bit vector. The cases verify that shifting by an immediate byte count moves bytes across the vector as expected and zero-fills vacated positions.

## Important APIs/Data Structures
- `__lsx_vbsll_v` is the only intrinsic under test.
- `__m128i` holds the source vector, result, and expected output.
- `ASSERTEQ_64` is used for result verification.

## Control Flow
- `main` contains a small sequence of hand-built input/output examples.
- Each example sets `__m128i_op0`, computes `__m128i_out = __lsx_vbsll_v(__m128i_op0, imm)`, and validates the result.
- Shift amounts such as `0x1`, `0x17`, `0x15`, and `0xf` intentionally cover both small and large byte displacements.

## Dependencies
- Includes `lsxintrin.h` for the intrinsic definition.
- Includes `../simd_correctness_check.h` for `ASSERTEQ_64`.
- Relies on `-mlsx -w -fno-strict-aliasing` from the testsuite directive.

## Integration Points
- Serves as a narrow semantic regression test for the LSX byte-shift-left intrinsic in GCC's LoongArch testsuite.
- Helps confirm both immediate lowering and runtime semantics for cross-byte vector movement.

## Risks
- The file has very little abstraction, so any misunderstanding of byte order or lane layout directly becomes an incorrect expected constant.
- Because only one intrinsic is covered, this file is precise but not diagnostic for related shift instructions.

## Test/Build Signals
- Requires an LSX-enabled compile.
- Passes only if each `ASSERTEQ_64` succeeds at runtime.
- No codegen shape is asserted; the signal is pure semantic correctness.
