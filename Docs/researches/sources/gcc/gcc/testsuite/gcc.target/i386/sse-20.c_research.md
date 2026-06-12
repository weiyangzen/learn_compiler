# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse-20.c

## Purpose
This compile-only size-optimization regression for PR target/13685 checks that mixing scalar control flow, library calls, and MMX-to-SSE conversion intrinsic usage compiles correctly under `-Os`.

## Important APIs/Data Structures
The relevant types are manually declared vector types `__m128` and `__m64`. The key builtin is `__builtin_ia32_cvtpi2ps`, and the external side-effect function is `puts`.

## Control Flow
`main` calls `foo(0,0,0)` and returns. `foo` initializes an all-zero XMM vector, then in a loop while `n > 64` prints an empty string, converts the MMX value `*src` into the low part of the XMM register, stores it through `dst`, and decrements `n`. For the actual call site the loop never executes, but the body must still compile correctly.

## Dependencies
It depends on SSE support, the builtin conversion from MMX to SSE, and ordinary C library declarations for `puts`.

## Integration Points
This is a compile regression targeting code generation stability rather than runtime semantics. The dead-at-callsite loop still keeps the intrinsic path live for compilation.

## Risks
Because the exercised path is not run, the test cannot catch runtime semantic errors. Its main value is preventing compile-time regressions or poor code shaping around the intrinsic.

## Test/Build Signals
Success is compile-only completion with `-Os -msse`.
