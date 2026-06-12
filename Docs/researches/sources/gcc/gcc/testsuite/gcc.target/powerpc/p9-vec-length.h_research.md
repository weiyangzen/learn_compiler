# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/p9-vec-length.h

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.
- Header-style test support file that defines shared data layouts, macros, or generated test bodies consumed by sibling `.c` tests in the same family.
- Exercises the tree vectorizer on PowerPC so the backend emits ISA-specific vector instructions and expected loop-shape decisions.

## Important APIs/data structures
- Preprocessor scaffolding: TEST_ALL.

## Control flow
- This header contributes declarations/macros that are instantiated by including translation units; control flow is realized in the consumers rather than inside the header itself.

## Dependencies
- Direct includes: `stdint.h`

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.

## Risks
- The main risk is overfitting to a single expected lowering strategy when GCC could legally choose an equivalent implementation in future backend revisions.

## Test/build signals
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
