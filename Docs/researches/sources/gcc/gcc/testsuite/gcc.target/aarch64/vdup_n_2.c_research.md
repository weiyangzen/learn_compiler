# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vdup_n_2.c

## Purpose
- AArch64 Advanced SIMD scalar-to-vector duplication intrinsic coverage. It is an execute-time test that checks observable results rather than assembler alone. The test also inspects final assembly for specific AArch64 mnemonics.

## Important APIs/Data Structures
- Functions or generated entry points under test: test_dup_1, __builtin_shuffle.
- Key intrinsics/builtins referenced directly: __builtin_shuffle.
- Assembler patterns/oracles: \[ \t\]*dup\[ \t\]+v\[0-9\]+\.2s, ?v\[0-9\]+\.s\\\[\[01\]\\\]; zip; \[ \t\]*dup\[ \t\]+v\[0-9\]+\.2s, ?v\[0-9\]+\.s\\\[\[01\]\\\] (expected 1x).

## Control Flow
- Control flow is split across small leaf helpers so GCC lowers each pattern in isolation: test_dup_1, __builtin_shuffle.
- Conditional checks appear 1 time(s), typically for early-break logic, lane validation, or abort-on-mismatch behavior.
- Failure paths terminate immediately through `abort`/`__builtin_abort`, which keeps the runtime oracle simple.

## Dependencies
- DejaGnu harness directives constrain execution and options: dg-do run; dg-options "-O2 -fno-inline --save-temps".

## Integration Points
- Backend instruction selection is an explicit integration point because the file asserts specific mnemonics or body regexes.
- Runtime integration includes libgcc/libc support for the generated binary and stable execution semantics on AArch64 hardware or simulator.

## Risks
- The oracle is sensitive to backend spelling and scheduling changes; harmless instruction-selection refactors can require testcase updates.
- Execute tests can miss latent codegen issues if the chosen input values do not cover corner cases such as signed overflow boundaries or NaN behavior.

## Test/Build Signals
- Harness mode/options: dg-do run; dg-options "-O2 -fno-inline --save-temps".
- Counted assembler expectations: `\[ \t\]*dup\[ \t\]+v\[0-9\]+\.2s, ?v\[0-9\]+\.s\\\[\[01\]\\\]` x1.
- Assembler/body expectations: `\[ \t\]*dup\[ \t\]+v\[0-9\]+\.2s, ?v\[0-9\]+\.s\\\[\[01\]\\\]`; `zip`.
- Negative codegen checks: `zip` must not appear.
- A successful run means both compilation and runtime value checks passed without triggering `abort`.
