# Research: sources/gcc/gcc/testsuite/jit.dg/test-builtin-memcpy.c

## Purpose
This runtime testcase verifies that libgccjit can call a builtin `memcpy` implementation through the JIT API and return the destination pointer correctly.

## Important APIs/Data Structures
- Uses builtin-related function retrieval to model `memcpy`-style behavior with types `void *`, `const void *`, and `size_t`.
- Generated function `test_memcpy(dest, src, n)` forwards to the builtin and returns its pointer result.
- `verify_code` checks both the returned pointer and the copied value in destination storage.

## Control Flow
- `create_code` declares the three parameters, builds a call to the builtin function, and returns the call result directly.
- `verify_code` prepares native `src`/`dst` values, calls the generated function, and validates pointer identity plus copied bytes.

## Dependencies
- Depends on libgccjit builtin lookup and call construction plus `harness.h`.
- Relies on the backend lowering the builtin correctly.

## Integration Points
- Exercises a common intrinsic-like library operation from generated code.
- Useful for ensuring pointer typing and const qualification survive across builtin calls.

## Risks
- Misdeclared pointer types would still compile but fail at runtime or corrupt memory.
- Builtin lowering may differ from ordinary imported function calls, so regressions can be isolated here.

## Test/Build Signals
- Runtime pass requires returned pointer equality and successful byte copy (`dst == 42` in the test).
- This is a direct correctness check of both call semantics and memory effect.
