# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/zbb-min-max-07-run.c

## Purpose
Provides runtime coverage for a Zbb lowering case, complementing compile-only assembler scans elsewhere in the family. The checks are aimed at edge values that can be mishandled when the backend changes compare, min/max, or sign/zero-extension transformations.

## Important APIs/Data Structures
- Test entry points: `__attribute__, main`.
- Backend-facing builtins/intrinsics: `__builtin_abort`.
- Other GCC attributes in play: `noinline`.
- Local macro layer: `INT_MAX, INT_MIN, UINT_MAX, CHECK`.

## Control Flow
The file contains runtime logic instead of a pure compile probe. Across the visible code there are 1 loop construct(s), 1 conditional(s), 0 switch statement(s), and 4 ternary expression(s); those branches exist to cover correctness corner cases rather than to model a reusable algorithm.

## Dependencies
- Compiler options under test: `-O2`.
- Harness mode and gating: `/* { dg-do run { target { rv64 && riscv_zbb } } } */`.
- Backend entry points exercised directly: `__builtin_abort`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. At the compiler boundary it drives target hooks through `__builtin_abort`. In practice this means a small C idiom is being used as a proxy for one specific instruction pattern or extension-specific backend combine.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.
- Builtin spelling, availability rules, or header prototypes are coupled to these checks; front-end and backend regressions can look similar.

## Test/Build Signals
- `/* { dg-do run { target { rv64 && riscv_zbb } } } */`
- `/* { dg-options "-O2" } */`
