# Research: sources/gcc/gcc/testsuite/gcc.c-torture/execute/printf-2.c

## Purpose
This testcase exercises formatted output expansion and libc-call result accounting within GCC's `gcc.c-torture/execute` harness. It belongs to the `printf` testcase family and is intended to execute successfully after compilation, using runtime behavior rather than compile-only diagnostics as the final oracle. The source provides a `main` entry point that drives the reduced scenario and turns any regression into an abnormal termination or mismatched observable result. DejaGnu directives further constrain execution with dg-skip-if: requires io" { avr-*-*, requires io" { freestanding, dg-require-effective-target: unwrapped, fileio.

## Important APIs/Data Structures
- Function definitions under test: write_file, main.

## Control Flow
Execution flows through write_file, main. The control shape is compact but non-trivial, containing 7 conditional checks, 2 `for` loops. Failure paths terminate via `abort` or `__builtin_abort`, making the runtime oracle explicit and easy for the testsuite to observe.

## Dependencies
- Header dependencies: <stdio.h>, <stdlib.h>, <string.h>, "gcc_tmpnam.h".
- Library or runtime calls observed in the source: abort, printf, strcmp.
- Harness dependencies from DejaGnu directives: dg-skip-if: requires io" { avr-*-*, requires io" { freestanding, dg-require-effective-target: unwrapped, fileio.

## Integration Points
The file integrates with the GCC testsuite through the `gcc.c-torture/execute` convention: compile the testcase, run the produced binary, and treat abnormal termination or mismatched output as failure. `main` is the concrete handoff point between generated code and the harness, because it encapsulates the scenario and emits the final pass/fail signal. Observable output is part of the integration contract here, so backend or libc-call lowering must preserve both side effects and return values. Directive metadata influences where or how the test runs: dg-skip-if: requires io" { avr-*-*, requires io" { freestanding, dg-require-effective-target: unwrapped, fileio. The source path `sources/gcc/gcc/testsuite/gcc.c-torture/execute/printf-2.c` is itself an integration point because GCC's regression infrastructure groups and schedules it by directory semantics and filename identity.

## Risks
Output-based or return-value-based checks can be affected by libc behavior, target-specific builtin expansion, or freestanding versus hosted assumptions. String and memory cases are vulnerable to miscompilations in builtin folding, alias reasoning, or object-size inference where optimized calls differ from their library semantics.

## Test/Build Signals
DejaGnu metadata present in the source: dg-skip-if: requires io" { avr-*-*, requires io" { freestanding, dg-require-effective-target: unwrapped, fileio. A standalone `main` function confirms the file is self-checking at runtime and does not depend on an external driver. `abort`-based assertions provide the dominant pass/fail signal. Formatted output appears in the testcase, so successful execution may depend on both emitted text and the numeric return value from printing functions.
