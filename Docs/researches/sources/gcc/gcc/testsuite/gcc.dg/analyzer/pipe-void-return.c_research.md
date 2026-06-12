# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/pipe-void-return.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.dg/analyzer/pipe-void-return.c` validates the analyzer's file-descriptor state machine for `pipe`. It covers success/failure splits, descriptor leaks, and uninitialized descriptor use, with expected diagnostics `use of uninitialized value 'fds\\\[0\\\]', use of uninitialized value 'fds\\\[1\\\]'`.

## Important APIs/Data Structures
Defined entry points/helpers: `void test_unchecked (void) {`. Important called APIs/builtins: `close`, `pipe`.

## Control Flow
Diagnostic anchors are attached directly to the operations that should trigger the analyzer, so execution is meant to reach those statements on the intended path.

## Dependencies
Test-harness dependencies are expressed with dg directives such as `dg-additional-options`, `dg-message`, `dg-warning`, `dg-warning`.

## Integration Points
Integration is through analyzer-specific builtin hooks from `analyzer-decls.h` and the corresponding state-machine or summary logic in the analyzer.

## Risks
The main maintenance risk is diagnostic drift: wording, caret locations, path formatting, or event counts may change even if the underlying analyzer behavior stays correct.

## Test/Build Signals
The file has 4 dg directives/expectation lines, including 2 warning matchers, 1 note/path matchers, and 0 bogus guards. Positive build signal: the analyzer should emit the inline warning(s) named in the source.
