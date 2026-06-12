# Research: sources/gcc/gcc/testsuite/c-c++-common/fhardened-3.c

## Purpose
This testcase validates `-fhardened` expansion into lower-level hardening options, macros, warnings, or emitted code on supported targets. The source comment identifies the focus as: Test that we don't get any diagnostic coming from libc headers. DejaGnu runs it as a `compile { target *-*-linux* *-*-gnu*` testcase, so the file itself is the complete unit under test rather than application code.

## Important APIs/Data Structures
Primary callable entry points or helpers: `main`. Included support headers: `stdio.h`. Harness control primitives present: `dg-do`, `dg-options`, `dg-warning`.

## Control Flow
Runtime-oriented cases funnel through `main`, which sets up the inputs, executes the narrow scenario under test, and aborts or returns when an invariant fails.

## Dependencies
Source-level dependencies: `stdio.h`. Compiler-option dependencies are explicit: `"-fhardened -O0"`.

## Integration Points
The file integrates with GCC through the DejaGnu testsuite, which compiles or runs it as an isolated specimen and evaluates the embedded expectations.

## Risks
The oracle includes diagnostic text, so wording churn or column shifts can break the test even when the underlying semantic behavior is unchanged. Target-specific gating means failures may only appear on certain ABIs or backends, which raises reproduction cost.

## Test/Build Signals
Primary harness mode: `compile { target *-*-linux* *-*-gnu*`. Compiler flags under test: `"-fhardened -O0"`. Expected diagnostics are part of the build signal, so the compiler must emit the annotated warnings or errors at the intended locations.
