# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/orr_u32.c

## Purpose
This file exercises vector OR lowering for `svorr_u32_m` on unsigned 32-bit lanes. It combines vector-vector, scalar-register, and immediate forms across `_m`, `_z`, and `_x` interfaces to verify the backend's constant folding and predication choices.

## Important APIs/Data Structures
- Harness macros used here: `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZX`.
- ACLE intrinsics exercised: `svorr_u32_m`, `svorr_m`, `svorr_n_u32_m`, `svorr_u32_z`, `svorr_z`, `svorr_n_u32_z`, `svorr_u32_x`, `svorr_x`, `svorr_n_u32_x`.
- Types visible in the test surface: `svuint32_t`, `uint32_t`.

## Control Flow
Each test is straight-line and built around one logical OR. Depending on the form, the wrapper may duplicate a scalar value into a vector register, materialize an immediate, establish a predicate-controlled `movprfx`, and then emit either a predicated OR or an unpredicated immediate/vector OR for `_x` cases.

## Dependencies
- `test_sve_acle.h` provides the `TEST_*` macro harness, fixed register naming conventions, and ACLE declaration context.
- The backend must support SVE predicate and vector logical instructions for the lane width encoded by the intrinsic name.

## Integration Points
- The file cross-checks typed ACLE entry points against overloaded/generic forms, for example `svorr_u32_m`, `svorr_n_u32_m` versus `svorr_m`, `svorr_z`.
- It connects the ACLE logical intrinsic family to backend pattern selection for predicate or vector logical instructions, especially when inactive-lane semantics require `movprfx` or when immediates can use specialized OR encodings.

## Risks
- Immediate forms sit on encoding boundaries, so a backend change can move a case from direct OR-immediate encoding to constant materialization or vice versa.
- For `_x` forms, the backend is allowed to exploit unpredicated OR instructions; the tests rely on that canonicalization remaining stable.

## Test/Build Signals
- 373 lines in the source file
- 37 macro-generated test cases
- primary harness macros: `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZX`
- includes: `"test_sve_acle.h"`
- observed key mnemonics: `orr`, `ret`, `mov`, `movprfx`
- pass/fail signal is the `check-function-bodies` DejaGnu match against the regex comments rather than runtime execution
