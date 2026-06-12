# Research: sources/gcc/gcc/testsuite/gcc.dg/fixed-point/binary.c

## Purpose
This file is a GCC `gcc.dg` regression test for fixed-point extension semantics and conversions. It validates behavior by executing a small test program under the DejaGnu harness.

## Important APIs/Data Structures
- Macro `BINARY` drives repeated test cases or expected constants.
- Macro `FRACT_SAT_BINARY` drives repeated test cases or expected constants.
- Macro `FRACT_SAT_UNS_BINARY` drives repeated test cases or expected constants.
- Function `main()` is a direct compilation or runtime probe.

## Control Flow
Execution flows through `main`, which drives the semantic check and aborts on a mismatch. A `dg-do run` directive means the compiled program must execute successfully, so control flow matters at runtime.

## Dependencies
- Depends primarily on the DejaGnu `gcc.dg` harness and the compiler front end handling this translation unit.

## Integration Points
- Integrated through the `gcc.dg` DejaGnu harness, which interprets embedded `dg-*` comments as the test contract.
- Runtime checks integrate with the harness by aborting on failure instead of printing diagnostics.

## Risks
- Fixed-point support varies by target and mode configuration, so missing extension support can mask or skew failures.

## Test/Build Signals
- Harness directives present: `dg-do`, `dg-options`.
- Key option lines: `/* { dg-options "-std=gnu99" } */`.
- A passing run requires the program to exit normally without hitting `abort` or `__builtin_abort`.
