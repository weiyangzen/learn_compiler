# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vect-prefetch-drop.c

## Purpose
- vectorizer interaction with prefetch/drop decisions. It is compile-only and mainly guards instruction selection or vectorizer decisions. The test also inspects final assembly for specific AArch64 mnemonics.

## Important APIs/Data Structures
- Functions or generated entry points under test: foo.
- Key intrinsics/builtins referenced directly: __builtin_prefetch.
- Assembler patterns/oracles: prfm; fadd\tz\[0-9\]+.d, p\[0-9\]+/m, z\[0-9\]+.d, z\[0-9\]+.d.

## Control Flow
- Control flow is split across small leaf helpers so GCC lowers each pattern in isolation: foo.
- The source contains 1 explicit loop(s), which are the vectorizer or runtime-check focal point.

## Dependencies
- The file depends mainly on the GCC testsuite harness and the AArch64 backend selected by its dg options.

## Integration Points
- Backend instruction selection is an explicit integration point because the file asserts specific mnemonics or body regexes.

## Risks
- The oracle is sensitive to backend spelling and scheduling changes; harmless instruction-selection refactors can require testcase updates.

## Test/Build Signals
- Assembler/body expectations: `prfm`; `fadd\tz\[0-9\]+.d, p\[0-9\]+/m, z\[0-9\]+.d, z\[0-9\]+.d`.
- Negative codegen checks: `prfm` must not appear.
- A successful build means the file compiled and its post-compile scans matched the expected backend behavior.
