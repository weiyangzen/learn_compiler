# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vect-movi.c

## Purpose
- immediate vector constant formation coverage. It is an execute-time test that checks observable results rather than assembler alone. The test also inspects final assembly for specific AArch64 mnemonics.

## Important APIs/Data Structures
- Functions or generated entry points under test: movi_msl8, movi_msl16, mvni_msl8, mvni_msl16, movi_float_lsl24.
- Assembler patterns/oracles: movi\\tv\[0-9\]+\.\[42\]s, 0xab, msl 8; movi\\tv\[0-9\]+\.\[42\]s, 0xab, msl 16; mvni\\tv\[0-9\]+\.\[42\]s, 0xab, msl 8; mvni\\tv\[0-9\]+\.\[42\]s, 0xab, msl 16.
- Local macros shape the test surface: N, CHECK_ARRAY.

## Control Flow
- Control flow is split across small leaf helpers so GCC lowers each pattern in isolation: movi_msl8, movi_msl16, mvni_msl8, mvni_msl16, movi_float_lsl24.
- The source contains 6 explicit loop(s), which are the vectorizer or runtime-check focal point.
- Conditional checks appear 1 time(s), typically for early-break logic, lane validation, or abort-on-mismatch behavior.
- Failure paths terminate immediately through `abort`/`__builtin_abort`, which keeps the runtime oracle simple.

## Dependencies
- DejaGnu harness directives constrain execution and options: dg-do run; dg-options "-O3 --save-temps -fno-inline".
- Target feature gating is explicit via `#pragma GCC target`: +nosve.

## Integration Points
- Backend instruction selection is an explicit integration point because the file asserts specific mnemonics or body regexes.
- Runtime integration includes libgcc/libc support for the generated binary and stable execution semantics on AArch64 hardware or simulator.

## Risks
- The oracle is sensitive to backend spelling and scheduling changes; harmless instruction-selection refactors can require testcase updates.
- Execute tests can miss latent codegen issues if the chosen input values do not cover corner cases such as signed overflow boundaries or NaN behavior.
- Feature gating assumes a non-SVE code path; target-default changes could invalidate the intended backend path.

## Test/Build Signals
- Harness mode/options: dg-do run; dg-options "-O3 --save-temps -fno-inline".
- Assembler/body expectations: `movi\\tv\[0-9\]+\.\[42\]s, 0xab, msl 8`; `movi\\tv\[0-9\]+\.\[42\]s, 0xab, msl 16`; `mvni\\tv\[0-9\]+\.\[42\]s, 0xab, msl 8`; `mvni\\tv\[0-9\]+\.\[42\]s, 0xab, msl 16`.
- A successful run means both compilation and runtime value checks passed without triggering `abort`.
