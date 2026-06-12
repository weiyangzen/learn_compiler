# Research: sources/gcc/gcc/testsuite/c-c++-common/builtin-convertvector-3.c

## Purpose
Exercises `__builtin_convertvector` diagnostics or code generation. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is driven through builtins such as `__builtin_convertvector`.

## Important APIs and Data Structures
- Functions under test: `foo`.
- Builtin entry points: `__builtin_convertvector`.
- Attribute-related surface: `__attribute__`.

## Control Flow
The file has only lightweight executable structure. Compilation itself is the assertion, so the control-flow shape mainly exists to anchor warnings, errors, or optimizer dumps on stable source lines.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `/* { dg-options "-O2" } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/builtin-convertvector-3.c`, so exact source spelling and line placement are part of the contract.

## Risks
- The main risk is semantic drift between the test's narrow expectation and later compiler changes that preserve user-visible behavior but alter internal form.

## Test and Build Signals
- Harness mode: `compile`.
- Build options/signals: `/* { dg-options "-O2" } */`.
