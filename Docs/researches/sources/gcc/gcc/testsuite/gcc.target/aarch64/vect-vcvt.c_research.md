# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vect-vcvt.c

## Purpose
- vector conversion instruction selection coverage. It is an execute-time test that checks observable results rather than assembler alone. The test also inspects final assembly for specific AArch64 mnemonics.

## Important APIs/Data Structures
- Assembler patterns/oracles: fcvtzs\\t(w|s)\[0-9\]+, s\[0-9\]+; fcvtzs\\t(x|d)\[0-9\]+, d\[0-9\]+; fcvtzs\\tv\[0-9\]+\.2s, v\[0-9\]+\.2s; fcvtzs\\tv\[0-9\]+\.4s, v\[0-9\]+\.4s; fcvtzs\\tv\[0-9\]+\.2d, v\[0-9\]+\.2d.
- Local macros shape the test surface: NUM_TESTS, DELTA, TEST, BUILD_VARIANTS.

## Control Flow
- The source contains 3 explicit loop(s), which are the vectorizer or runtime-check focal point.
- Conditional checks appear 1 time(s), typically for early-break logic, lane validation, or abort-on-mismatch behavior.
- Failure paths terminate immediately through `abort`/`__builtin_abort`, which keeps the runtime oracle simple.

## Dependencies
- Direct includes: arm_neon.h.
- DejaGnu harness directives constrain execution and options: dg-do run; dg-options "-O3 --save-temps -ffast-math".
- The test depends on GCC exposing the expected AArch64 NEON builtin types and intrinsic declarations from `arm_neon.h`.

## Integration Points
- Backend instruction selection is an explicit integration point because the file asserts specific mnemonics or body regexes.
- Runtime integration includes libgcc/libc support for the generated binary and stable execution semantics on AArch64 hardware or simulator.

## Risks
- The oracle is sensitive to backend spelling and scheduling changes; harmless instruction-selection refactors can require testcase updates.
- Execute tests can miss latent codegen issues if the chosen input values do not cover corner cases such as signed overflow boundaries or NaN behavior.

## Test/Build Signals
- Harness mode/options: dg-do run; dg-options "-O3 --save-temps -ffast-math".
- Assembler/body expectations: `fcvtzs\\t(w|s)\[0-9\]+, s\[0-9\]+`; `fcvtzs\\t(x|d)\[0-9\]+, d\[0-9\]+`; `fcvtzs\\tv\[0-9\]+\.2s, v\[0-9\]+\.2s`; `fcvtzs\\tv\[0-9\]+\.4s, v\[0-9\]+\.4s`; `fcvtzs\\tv\[0-9\]+\.2d, v\[0-9\]+\.2d`; `fcvtzu\\t(w|s)\[0-9\]+, s\[0-9\]+`.
- A successful run means both compilation and runtime value checks passed without triggering `abort`.
