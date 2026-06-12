# Research: sources/gcc/gcc/testsuite/gcc.target/i386/excess-precision-3.c

## Purpose
This is a runtime regression test for the i386 backend or headers. It executes the compiled program and uses assertions, `abort`, or comparison helpers to validate the targeted x86 behavior directly.

## Important APIs/Data Structures
- Functions defined: `test_assign`, `test_init`, `test_cast`, `check_float`, `check_double`, `check_double_va`, `test_call`, `return_float`, `return_double1`, `return_double2`
- Builtins/intrinsics touched: `__builtin_isinf`, `__builtin_isnormal`, `__builtin_isfinite`, `__builtin_isgreater`, `__builtin_isgreaterequal`, `__builtin_isless`, `__builtin_islessequal`, `__builtin_islessgreater`
- Included files: `float.h`, `stdarg.h`

## Control Flow
The file exposes a normal test-driver flow rooted at `main`, which sequences helper calls `test_assign`, `test_init`, `test_cast`, `test_call`, `test_return`, `test_builtin`, `exit` before returning success or triggering a failure path.

## Dependencies
- Headers/templates: `float.h`, `stdarg.h`
- Compiler options: `-Wno-old-style-definition -O2 -mfpmath=387 -fexcess-precision=standard`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- It exercises x86-specific interfaces such as `__builtin_isinf`, `__builtin_isnormal`, `__builtin_isfinite`, `__builtin_isgreater`, `__builtin_isgreaterequal`, `__builtin_isless`, `__builtin_islessequal`, `__builtin_islessgreater`, coupling the test to backend builtin or intrinsic support.

## Risks
- Runtime outcomes may depend on host CPU feature availability, library behavior, or floating-point environment details when the test is executed natively.

## Test/Build Signals
- Harness mode: `run`
- Primary options: `-Wno-old-style-definition -O2 -mfpmath=387 -fexcess-precision=standard`
