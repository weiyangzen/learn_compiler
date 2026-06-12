# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/not_u64.c

## Purpose
This file checks vector bitwise NOT lowering for `svnot_u64_m` on unsigned 64-bit lanes. It covers merge, zeroing, and don't-care predicate forms so the backend has to honor both lane width and destination aliasing rules.

## Important APIs/Data Structures
- Harness macros used here: `TEST_UNIFORM_Z`.
- ACLE intrinsics exercised: `svnot_u64_m`, `svnot_m`, `svnot_u64_z`, `svnot_z`, `svnot_u64_x`, `svnot_x`.
- Types visible in the test surface: `svuint64_t`.

## Control Flow
Each wrapper is linear: optional `movprfx` setup to preserve inactive lanes or retarget the destination, a single `not` instruction under `_m`, `_z`, or `_x` semantics, then `ret`. The distinction between tied and untied forms is encoded entirely through register movement before the final instruction.

## Dependencies
- `test_sve_acle.h` provides the `TEST_*` macro harness, fixed register naming conventions, and ACLE declaration context.
- The backend must support SVE predicate and vector logical instructions for the lane width encoded by the intrinsic name.

## Integration Points
- The file cross-checks typed ACLE entry points against overloaded/generic forms, for example `svnot_u64_m`, `svnot_u64_z` versus `svnot_m`, `svnot_z`.
- It connects the ACLE logical intrinsic family to backend pattern selection for predicate or vector logical instructions, especially when inactive-lane semantics require `movprfx` or when immediates can use specialized OR encodings.

## Risks
- `_m`, `_z`, and `_x` forms have different inactive-lane contracts. Regressions often show up as missing or misplaced `movprfx` rather than the wrong final `not` mnemonic.

## Test/Build Signals
- 83 lines in the source file
- 8 macro-generated test cases
- primary harness macros: `TEST_UNIFORM_Z`
- includes: `"test_sve_acle.h"`
- observed key mnemonics: `not`, `ret`, `mov`, `movprfx`
- pass/fail signal is the `check-function-bodies` DejaGnu match against the regex comments rather than runtime execution
