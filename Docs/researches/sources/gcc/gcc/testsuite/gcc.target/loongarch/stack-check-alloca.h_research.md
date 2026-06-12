# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/stack-check-alloca.h

## Purpose
This file is a GCC testsuite header fixture named `stack-check-alloca.h` under `sources/gcc/gcc/testsuite/gcc.target/loongarch`. It is consumed by neighboring testcases rather than executed standalone, so pass/fail signals come from the `.c` files that include it. It exists as a shared helper for neighboring LoongArch stack-check tests, so the real contract is the helper shape that included test files compile and inspect. The visible callable surface is g, f_caller.

## Important APIs/data structures
- Function definitions in the file: g, f_caller.
- Target-specific builtin or intrinsic entry points: __builtin_alloca.
- GCC attributes used as part of the contract: noinline, noipa.

## Control flow
- The header provides helper declarations and function bodies that are pulled into sibling tests; it is not meant to execute standalone.
- Named function entry points participating directly in this flow are g, f_caller.

## Dependencies
- This helper header has no standalone `dg-do` contract; gating is inherited from including tests, with local effective-target requirements resolving to none.
- Local macro definitions that shape the testcase: alloca.
- Attribute parsing or semantics depend on GCC understanding: noinline, noipa.
- Because this is a helper header, its main dependency is inclusion from sibling `.c` files that provide the surrounding `SIZE` definitions and DejaGnu directives.

## Integration points
- The file integrates with the GCC testsuite harness through DejaGnu directives embedded in comments, which turn diagnostics, dumps, or assembler fragments into pass/fail signals.
- Source calls to __builtin_alloca integrate front-end declarations with target-specific builtin expansion in the backend.
- GCC attribute or pragma processing is part of the contract via noinline, noipa, so both parser and target-option plumbing are exercised.
- Stack-check files integrate closely with prologue expansion and CFA emission, so they probe the boundary between the generic stack-check pass and the LoongArch backend frame code.

## Risks
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption issues can remain invisible if the emitted text still matches expectations.
- As a shared header fixture, accidental changes can fan out into several sibling failures, while the header alone gives no standalone signal until included elsewhere.
- Prologue and CFA checks are sensitive to backend scheduling or frame-layout refactors, so legitimate implementation changes may require coordinated test updates.

## Test/build signals
- This helper header has no direct harness mode; build signals appear only when including testcases compile or run.
- The main success signal is successful compilation or execution under the requested target/options, with little extra post-processing in the harness.
