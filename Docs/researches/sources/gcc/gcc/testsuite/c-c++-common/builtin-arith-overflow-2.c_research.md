# Research: sources/gcc/gcc/testsuite/c-c++-common/builtin-arith-overflow-2.c

## Purpose
PR c/68120 - can't easily deal with integer overflow at compile time. The test is expected to execute under DejaGnu rather than only compile. The interesting compiler surface is driven through builtins such as `__builtin_op_overflow`, `__builtin_printf`.

## Important APIs and Data Structures
- Functions under test: `runtime_assert`, `main`.
- Builtin entry points: `__builtin_op_overflow`, `__builtin_printf`.
- Attribute-related surface: `__attribute__`.
- File-scope state worth noticing: `int nfails;`.

## Control Flow
`main` expands a large macro matrix that feeds signed and unsigned edge cases into overflow builtins. Each iteration compares the builtin's overflow flag and result storage against an independently computed expectation.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `/* { dg-additional-options "-Wno-long-long" } */`.
- Target gating matters: `/* { dg-skip-if "Program too big" { "avr-*-* pdp11*-*-*" } } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/builtin-arith-overflow-2.c`, so exact source spelling and line placement are part of the contract.

## Risks
- Target-specific skips or requirements show that behavior is architecture- or runtime-dependent and may not generalize across all configurations.

## Test and Build Signals
- Harness mode: `run`.
- Build options/signals: `/* { dg-additional-options "-Wno-long-long" } */`.
- Target gating: `/* { dg-skip-if "Program too big" { "avr-*-* pdp11*-*-*" } } */`.
