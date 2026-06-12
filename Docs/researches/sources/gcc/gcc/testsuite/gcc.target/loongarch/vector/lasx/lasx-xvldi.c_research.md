# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvldi.c

## Purpose
This runtime test validates the semantic result of `__lasx_xvldi` for several signed immediate values. It confirms that each immediate expands to the expected replicated or packed 256-bit constant image, including both positive and negative encoded forms.

## Important APIs/Data Structures
- `__m256i` is used for the expected vector and the produced vector.
- `__lasx_xvldi(int imm)` is the only tested intrinsic.
- `ASSERTEQ_64` is called after each `xvldi` invocation.
- The file keeps the standard generated boilerplate declarations, but only the integer vector path is actually used.

## Control Flow
- `main` is a short linear sequence of nine intrinsic calls.
- Each block writes an expected result vector, calls `__lasx_xvldi` with a literal immediate such as `-4080`, `1724`, `-943`, `1820`, `-3214`, or `2845`, and asserts equality.
- Several immediates are repeated later in the file, which provides a small consistency check that duplicate uses produce the same constant image.
- There is no branching or computed expectation logic.

## Dependencies
- DejaGnu options: `-mlasx -w -fno-strict-aliasing`.
- `<lasxintrin.h>` for the intrinsic declaration.
- `../simd_correctness_check.h` for the runtime checker.
- LASX runtime execution support.

## Integration Points
- Complements compile-only `xvldi` pattern tests by checking runtime value semantics directly.
- Exercises the builtin interface from C source to lowered machine behavior without depending on assembler regexes.
- Uses exact expected vector images, so it is a good cross-check against any backend encoding or decode mismatch.

## Risks
- The immediate sample set is small compared with the full `xvldi` encoding space.
- The file proves the produced value, not the exact instruction sequence.
- Duplicate cases strengthen determinism slightly, but they do not broaden semantic coverage much.

## Test/Build Signals
- A pass means all nine `ASSERTEQ_64` checks succeed and `main` returns `0`.
- The chosen immediates yield visibly different constant layouts, including replicated signed byte patterns and larger packed fields.
- There are no `dg-final` assembly requirements in this file.
