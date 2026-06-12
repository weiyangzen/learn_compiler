# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic-param.c

## Purpose
This compile-only negative test verifies that GCC enforces the builtin arity of `__atomic_exchange_n`. It does not test runtime semantics; it tests builtin signature validation.

## Important APIs/Data Structures
- ``main` calls `__atomic_exchange_n` with too few and too many arguments.`
- `Two `dg-error` annotations define the expected parser/semantic diagnostics.`

## Control Flow
The source intentionally emits malformed calls in `main`. The testcase passes only if GCC diagnoses each one at the annotated line.

## Dependencies
Target/runtime gating comes from `dg-require-effective-target sync_int_long `.

## Integration Points
The file covers early builtin checking in the C front end before any lowering to generic atomic IR occurs. The opening source comment frames the testcase as: Test __atomic routines for invalid memory model errors. This only needs to be tested on a single size..

## Risks
Because it keys off diagnostic categories and text, front-end error wording changes can force testcase adjustments even when behavior remains correct.

## Test/Build Signals
The primary harness mode is `dg-do compile `. Diagnostic matching is part of the pass condition via 2 expected error annotation(s).
