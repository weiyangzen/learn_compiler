# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/p9-vec-length-run-2.h

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.
- Header-style test support file that defines shared data layouts, macros, or generated test bodies consumed by sibling `.c` tests in the same family.
- Exercises the tree vectorizer on PowerPC so the backend emits ISA-specific vector instructions and expected loop-shape decisions.

## Important APIs/data structures
- Builtin interfaces under test: __builtin_abort.
- Preprocessor scaffolding: N1, decl, run.

## Control flow
- This header contributes declarations/macros that are instantiated by including translation units; control flow is realized in the consumers rather than inside the header itself.
- Primary entry points: main.
- Contains 2 explicit loop(s), which is significant because the test often relies on vectorization, alignment, or induction-variable lowering decisions.
- Runtime validation follows the usual GCC testsuite pattern: compute results, compare against expected values, and abort immediately on the first mismatch.

## Dependencies
- Direct includes: `p9-vec-length-2.h`

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.
- Included by sibling tests such as `sources/gcc/gcc/testsuite/gcc.target/powerpc/p9-vec-length-epil-run-2.c`, `sources/gcc/gcc/testsuite/gcc.target/powerpc/p9-vec-length-full-run-2.c`.

## Risks
- Runtime checks abort without recovery, which is good for testsuite clarity but gives limited diagnostic context unless DEBUG paths are enabled.

## Test/build signals
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
