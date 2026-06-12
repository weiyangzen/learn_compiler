# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/m128-check.h

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.
- Header-style test support file that defines shared data layouts, macros, or generated test bodies consumed by sibling `.c` tests in the same family.

## Important APIs/data structures
- Important data representations: __m128, __m128d, __m128i.
- Preprocessor scaffolding: ARRAY_SIZE, CHECK_ARRAY, CHECK_EXP, CHECK_FP_ARRAY, CHECK_FP_EXP, ESP_DOUBLE, ESP_FLOAT, NO_WARN_X86_INTRINSICS, PRINTF.

## Control flow
- This header contributes declarations/macros that are instantiated by including translation units; control flow is realized in the consumers rather than inside the header itself.
- Contains 4 explicit loop(s), which is significant because the test often relies on vectorization, alignment, or induction-variable lowering decisions.

## Dependencies
- Direct includes: `stdio.h`, `xmmintrin.h`, `emmintrin.h`

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.

## Risks
- The main risk is overfitting to a single expected lowering strategy when GCC could legally choose an equivalent implementation in future backend revisions.

## Test/build signals
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
