# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-return-1.c

## Purpose
Testsuite role: `run`. PR middle-end/11151. It is a runtime regression for preserving a callee return value when forwarding an activation record through GCC's legacy apply builtins.

## Important APIs/Data Structures
Exercises `__builtin_apply_args`, `__builtin_apply`, and `__builtin_return` as a forwarding trio for untyped call/return state. Defined functions: foo, bar, main. Harness directives present: dg-do, dg-xfail-run-if, dg-require-effective-target.

## Control Flow
`foo` returns `n + 1`; `bar` forwards its caller state through `__builtin_apply`/`__builtin_return`; `main` creates a stack cushion, invokes `bar(1)`, and aborts if the forwarded value is corrupted.

## Dependencies
Calls or references libc-style entry points such as abort. Harness dependencies: dg-require-effective-target=untyped_assembly; dg-xfail-run-if=PR36571 untyped return is char register" { "avr-*-*.

## Integration Points
The file participates in the `gcc.dg` DejaGnu harness and validates a narrow builtin-related compiler path.

## Risks
Target gating means failures may be configuration-specific rather than universally reproducible. The apply/return builtins are ABI-sensitive and intentionally rely on implementation-defined stack/register behavior.

## Test/Build Signals
Primary mode: run.
