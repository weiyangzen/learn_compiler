# Research: sources/gcc/gcc/testsuite/gcc.target/i386/cmpccxadd-1b.c

## Purpose
This file checks lowering of the CMPCCXADD intrinsics on x86-64. It verifies that each condition-code selector drives the expected instruction mnemonic family in generated assembly.

## Important APIs/Data Structures
- Functions defined: `cmpccxadd_test`
- Builtins/intrinsics touched: `_cmpccxadd_epi32`, `_cmpccxadd_epi64`
- Included files: `x86gprintrin.h`

## Control Flow
The file centers on a single function body, `cmpccxadd_test`. Its control flow is intentionally simple so the backend or intrinsic expansion being tested is the dominant source of observable behavior.

## Dependencies
- Headers/templates: `x86gprintrin.h`
- Compiler options: `-O0 -mcmpccxadd`
- Target gating: `/* { dg-do compile { target { ! ia32 } } } */`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- It exercises x86-specific interfaces such as `_cmpccxadd_epi32`, `_cmpccxadd_epi64`, coupling the test to backend builtin or intrinsic support.

## Risks
- The test is narrowly targeted, so small backend or ABI adjustments can invalidate its assumptions even when broader functionality still works.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-O0 -mcmpccxadd`
