# Research: sources/gcc/gcc/testsuite/jit.dg/test-pr117886-write-reproducer.c
## Purpose
Regression test for reproducer generation around `gcc_jit_context_new_array_constructor` when the constructor values originate from locals used as lvalues.

## Important APIs/Data Structures
Uses exported global array `global_intarr_123`, three local integers `a`, `b`, and `c`, and `gcc_jit_context_new_array_constructor` to create an array rvalue from those locals. The generated function is `initialize_intarr_123`.

## Control Flow
`create_code` creates the global array, emits a void initializer function, assigns `1`, `2`, and `3` into locals, casts the locals into the values array for the constructor, assigns the resulting array constructor into the global, and returns. `verify_code` first checks the global’s zero-initialized state, calls the generated function, and then checks that the three elements became `1`, `2`, and `3`.

## Dependencies
Depends on `libgccjit.h`, `harness.h`, and standard headers for local setup.

## Integration Points
This test ties together aggregate constructors, lvalue-to-rvalue handling, global assignment, and reproducer-safety for that path.

## Risks
The explicit cast of local lvalues into a `gcc_jit_rvalue *values[]` array reflects the bug surface: reuse of lvalues in constructor emission or reproducer dumping can easily go wrong.

## Test/Build Signals
The runtime signal is clear two-phase validation: zero-initialized before the call, populated after the generated initializer runs.
