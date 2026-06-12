# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/p9-vec-length-3.h

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.
- Header-style test support file that defines shared data layouts, macros, or generated test bodies consumed by sibling `.c` tests in the same family.
- Exercises the tree vectorizer on PowerPC so the backend emits ISA-specific vector instructions and expected loop-shape decisions.

## Important APIs/data structures
- Preprocessor scaffolding: N_double, N_float, N_int16_t, N_int32_t, N_int64_t, N_int8_t, N_uint16_t, N_uint32_t, N_uint64_t, N_uint8_t, and 1 more macros.

## Control flow
- This header contributes declarations/macros that are instantiated by including translation units; control flow is realized in the consumers rather than inside the header itself.
- Contains 1 explicit loop(s), which is significant because the test often relies on vectorization, alignment, or induction-variable lowering decisions.

## Dependencies
- Direct includes: `p9-vec-length.h`
- External linkage/contracts referenced from this file: `TYPE`.

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.
- Included by sibling tests such as `sources/gcc/gcc/testsuite/gcc.target/powerpc/p9-vec-length-epil-3.c`, `sources/gcc/gcc/testsuite/gcc.target/powerpc/p9-vec-length-full-3.c`.

## Risks
- The main risk is overfitting to a single expected lowering strategy when GCC could legally choose an equivalent implementation in future backend revisions.

## Test/build signals
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
