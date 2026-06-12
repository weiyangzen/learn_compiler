# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vect_mixed_sizes_14.c

## Purpose
- intrinsic-specific vector operation coverage. The primary oracle is regex matching over emitted function bodies.

## Important APIs/Data Structures
- Functions or generated entry points under test: foo.

## Control Flow
- Control flow is split across small leaf helpers so GCC lowers each pattern in isolation: foo.
- For compile-only cases, the effective control flow is secondary to the emitted body text matched by `check-function-bodies`.

## Dependencies
- DejaGnu harness directives constrain execution and options: dg-options "-O2 -ftree-vectorize".

## Integration Points
- Backend instruction selection is an explicit integration point because the file asserts specific mnemonics or body regexes.

## Risks
- The oracle is sensitive to backend spelling and scheduling changes; harmless instruction-selection refactors can require testcase updates.

## Test/Build Signals
- Harness mode/options: dg-options "-O2 -ftree-vectorize".
- `check-function-bodies` validates whole emitted function bodies against embedded regex comments.
- A successful build means the file compiled and its post-compile scans matched the expected backend behavior.
