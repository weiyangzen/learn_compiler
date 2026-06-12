# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/mmx-check.h

## Purpose
- Compile-time target test that checks whether GCC lowers this source into the expected PowerPC instructions, addressing modes, or diagnostics.
- Header-style test support file that defines shared data layouts, macros, or generated test bodies consumed by sibling `.c` tests in the same family.
- Verifies x86/MMX compatibility intrinsics as implemented on PowerPC VSX/Altivec translation layers.

## Important APIs/data structures
- Key callable units are the local test functions `do_test`, `main` that express the code pattern GCC is expected to optimize or diagnose.

## Control flow
- This header contributes declarations/macros that are instantiated by including translation units; control flow is realized in the consumers rather than inside the header itself.
- Primary entry points: do_test, main.

## Dependencies
- Direct includes: `stdio.h`, `stdlib.h`

## Integration points
- Lives under `gcc.target/powerpc`, so it integrates with the PowerPC-specific GCC testsuite and is selected by DejaGnu according to target features and option predicates.
- Included by sibling tests such as `sources/gcc/gcc/testsuite/gcc.target/powerpc/mmx-packs.c`, `sources/gcc/gcc/testsuite/gcc.target/powerpc/mmx-packssdw-1.c`, `sources/gcc/gcc/testsuite/gcc.target/powerpc/mmx-packsswb-1.c`, `sources/gcc/gcc/testsuite/gcc.target/powerpc/mmx-packuswb-1.c`, `sources/gcc/gcc/testsuite/gcc.target/powerpc/mmx-paddb-1.c`, `sources/gcc/gcc/testsuite/gcc.target/powerpc/mmx-paddd-1.c`, ....

## Risks
- The main risk is overfitting to a single expected lowering strategy when GCC could legally choose an equivalent implementation in future backend revisions.

## Test/build signals
- A passing compile usually means GCC emits the expected assembler or dump markers and avoids the forbidden ones.
