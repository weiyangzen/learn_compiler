# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/no-callee-saved-run-1a.c

## Purpose
This file is an x86 no-callee-saved-registers ABI regression test in GCC's `gcc.dg/torture` testsuite. It is exercised in `unspecified` mode. It calls a companion function marked with no callee-saved registers and relies on runtime checks in the other translation unit to validate argument delivery and register usage.

## Important APIs/data structures
Defined entrypoints/helpers: foo, bar, bad. Compiler attributes in play: no_callee_saved_registers. Builtin interfaces exercised: __builtin_abort. Important called APIs: bar0, __builtin_abort.

## Control flow
The main definitions are foo, bar, bad. Failures are reported by calling `abort` or `__builtin_abort`, which makes the test self-checking under `dg-do run`.

## Dependencies
External symbols or helpers: void bar0 (int, int, int, int, int, int, int, int, int) __attribute__ ((no_callee_saved_registers)). Builtin use: __builtin_abort. DejaGnu also compiles companion source files: no-callee-saved-run-1b.c.

## Integration points
The file plugs into the GCC DejaGnu testsuite through `dg-*` directives embedded in comments. The harness integration comes from standalone compilation rather than from a full self-contained executable entrypoint.

## Risks
Attribute-sensitive behavior is central here; changes in how GCC interprets no_callee_saved_registers could invalidate the regression signal. Builtin expansion and optimizer folding are part of the surface area, so backend or middle-end rewrites can change the observed behavior.

## Test/build signals
Key DejaGnu/build signals are `dg-additional-sources`: no-callee-saved-run-1b.c.
