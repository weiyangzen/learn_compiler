# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/mov-zero-1.c

## Purpose
This file verifies how GCC materializes floating zero values under `-mlsx`. The test expects the backend to synthesize zero with vector XOR instructions instead of using a slower or less canonical sequence.

## Important APIs/Data Structures
The file defines two tiny scalar functions, `get_double_zero` and `get_float_zero`, each returning the literal constant `0`. The important harness API is the `dg-final` `scan-assembler-times "vxor\\.v" 2` directive.

## Control Flow
There is no real control flow; each function just returns zero. The test's substance is entirely in the generated assembly pattern.

## Dependencies
The only dependency is the GCC testsuite harness. `dg-options` compile the file with `-O2 -mlsx`, which enables the backend behavior being checked.

## Integration Points
This file checks LSX-assisted constant materialization in otherwise scalar code. That matters because scalar floating constants can still be produced through vector register idioms on this target.

## Risks
The test is fragile with respect to backend strategy changes: a semantically correct but different zero-materialization sequence would fail it. It also says nothing about runtime correctness beyond the assumption that returning zero is trivial.

## Test/Build Signals
The file is compile-only. The expected signal is exactly two `vxor.v` occurrences in the generated assembly.
