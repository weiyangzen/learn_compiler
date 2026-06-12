# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-108.c

## Purpose
Stress test for instrumentation and non-call-exception handling in the presence of `_BitInt`, deliberate UB, and an inline helper with many arguments.

## Important APIs/Data Structures
Global `_BitInt(N1024) a`, inline `bar(_BitInt(N127) b, _BitInt(N256) c, ..., int *)`, builtin `__builtin_add_overflow_p`, null-pointer dereference, modulo by zero, `__int128` accumulation, and outer function `foo`.

## Control Flow
`foo` declares `x`, calls `bar` with many zero arguments, then spins on `while (x)`. Inside `bar`, the code intentionally executes `b %= 0`, dereferences null in a loop body, and forms an `__int128` sum to force code generation through fragile exceptional paths.

## Dependencies
Requires `bitint && int128`, `-O -fnon-call-exceptions -finstrument-functions -w`, and optional wider-width macros.

## Integration Points
Exercises middle-end and backend robustness around instrumented functions, exceptional memory ops, and mixed wide-integer modes.

## Risks
This is a crash-regression source: runtime correctness is irrelevant, but compiler stability under instrumentation and exceptional lowering is critical.

## Test/Build Signals
Compile-only signal. Any ICE or bad transformation is a failure.
