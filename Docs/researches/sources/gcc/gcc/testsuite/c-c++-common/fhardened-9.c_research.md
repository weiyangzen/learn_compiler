# Research: sources/gcc/gcc/testsuite/c-c++-common/fhardened-9.c

## Purpose
This testcase validates `-fhardened` expansion into lower-level hardening options, macros, warnings, or emitted code on supported targets. DejaGnu runs it as a `compile { target *-*-linux* *-*-gnu*` testcase, so the file itself is the complete unit under test rather than application code.

## Important APIs/Data Structures
There are no meaningful function bodies here; the observable API surface is the directive/declaration set itself. Harness control primitives present: `dg-do`, `dg-options`, `dg-warning`.

## Control Flow
There is essentially no runtime control flow; translation and post-build inspection are the behavior under test. Conditional checks appear 1 time(s), typically to encode pass/fail guards, target skips, or edge-case branches.

## Dependencies
The testcase is largely self-contained and depends more on GCC semantics plus the testsuite harness than on external headers. Compiler-option dependencies are explicit: `"-fhardened -U_FORTIFY_SOURCE -U_GLIBCXX_ASSERTIONS"`.

## Integration Points
The file integrates with GCC through the DejaGnu testsuite, which compiles or runs it as an isolated specimen and evaluates the embedded expectations.

## Risks
The oracle includes diagnostic text, so wording churn or column shifts can break the test even when the underlying semantic behavior is unchanged. Target-specific gating means failures may only appear on certain ABIs or backends, which raises reproduction cost.

## Test/Build Signals
Primary harness mode: `compile { target *-*-linux* *-*-gnu*`. Compiler flags under test: `"-fhardened -U_FORTIFY_SOURCE -U_GLIBCXX_ASSERTIONS"`. Expected diagnostics are part of the build signal, so the compiler must emit the annotated warnings or errors at the intended locations.
