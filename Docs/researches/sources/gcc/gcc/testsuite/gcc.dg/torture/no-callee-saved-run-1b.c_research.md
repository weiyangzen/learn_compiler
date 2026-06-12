# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/no-callee-saved-run-1b.c

## Purpose
This file is an x86 no-callee-saved-registers ABI regression test in GCC's `gcc.dg/torture` testsuite. It is exercised in `unspecified` mode. It defines the companion callee that validates nine incoming arguments, stresses repeated calls, and returns to the harness without corrupting execution state.

## Important APIs/data structures
Defined entrypoints/helpers: main. Compiler attributes in play: no_callee_saved_registers. Important called APIs: foo, bad, bar, bar0.

## Control flow
The main definitions are main. `main` acts as the test harness entrypoint. The test uses conditional checks to distinguish correct and regressed code generation paths. Looping is present, which keeps values live across iterations and increases register-allocation pressure.

## Dependencies
External symbols or helpers: void foo (void), void bad (void), int bar (int).

## Integration points
The file plugs into the GCC DejaGnu testsuite through `dg-*` directives embedded in comments.

## Risks
Attribute-sensitive behavior is central here; changes in how GCC interprets no_callee_saved_registers could invalidate the regression signal.

## Test/build signals
The main build signal is simply whether the testcase compiles or runs successfully under the torture harness.
