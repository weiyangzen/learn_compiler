# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vect_unary_1.c

## Purpose
- intrinsic-specific vector operation coverage. The primary oracle is regex matching over emitted function bodies.

## Important APIs/Data Structures
- Key intrinsics/builtins referenced directly: vector_size.
- Local macros shape the test surface: TEST2, TEST4.

## Control Flow
- For compile-only cases, the effective control flow is secondary to the emitted body text matched by `check-function-bodies`.

## Dependencies
- Direct includes: stdint.h.
- DejaGnu harness directives constrain execution and options: dg-options "-O3 -fno-math-errno --save-temps".
- Within the provided subset, this file is reused by: sources/gcc/gcc/testsuite/gcc.target/aarch64/vect_unary_2.c.

## Integration Points
- Backend instruction selection is an explicit integration point because the file asserts specific mnemonics or body regexes.

## Risks
- The oracle is sensitive to backend spelling and scheduling changes; harmless instruction-selection refactors can require testcase updates.

## Test/Build Signals
- Harness mode/options: dg-options "-O3 -fno-math-errno --save-temps".
- `check-function-bodies` validates whole emitted function bodies against embedded regex comments.
- A successful build means the file compiled and its post-compile scans matched the expected backend behavior.
