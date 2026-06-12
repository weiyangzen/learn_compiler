# Research: sources/gcc/gcc/testsuite/jit.dg/test-nested-contexts.c
## Purpose
Exercises parent and child JIT contexts by splitting a quadratic-solver build across top-, middle-, and bottom-level contexts and compiling nested levels independently.

## Important APIs/Data Structures
Defines `struct top_level`, `middle_level`, and `bottom_level` to hold cross-context state. Important APIs include `gcc_jit_context_new_child_context`, `gcc_jit_context_compile`, `gcc_jit_context_dump_to_file`, `gcc_jit_context_dump_reproducer_to_file`, and the usual function/type builders used for the quadratic example.

## Control Flow
The top context creates shared types and imported `sqrt`. A middle child context defines `calc_discriminant` and is compiled and verified. A bottom child context defines `test_quadratic`, dumps a reproducer that must rebuild its parents, and is then compiled and verified. `main` repeats the whole hierarchy multiple times to shake out state-management bugs.

## Dependencies
Depends on `libgccjit.h`, `harness.h`, and host stdio for the logfile and dump artifacts.

## Integration Points
This file is a direct integration test of cross-context object reuse, nested compilation, reproducer generation, dump emission, and harness-independent orchestration through a custom `main`.

## Risks
Child contexts are prone to ownership, symbol-visibility, and stale-state bugs. Reproducer dumping is especially sensitive because the bottom context depends on objects introduced in parent contexts.

## Test/Build Signals
Signals include non-null compilation results at middle and bottom levels, successful runtime checks for both `calc_discriminant` and `test_quadratic`, and successful dump/reproducer creation during repeated iterations.
