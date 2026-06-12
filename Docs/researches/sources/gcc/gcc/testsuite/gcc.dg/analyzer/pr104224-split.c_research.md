# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/pr104224-split.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.dg/analyzer/pr104224-split.c` is a multi-scenario uninitialized-value regression. It groups several reduced patterns and records which ones should warn, should remain xfailed, or should stay bogus-free via `uninitialized, uninitialized, uninitialized, uninitialized, bogus:uninitialized`.

## Important APIs/Data Structures
Defined entry points/helpers: `void func2(const struct test *t) {`, `void func1(struct test *t) {`, `int func3(int num) {`, `void func4(int *a, int max) {`, `void func5(const int *a, int max) {`, `int func6(const int *num) {`. Important called APIs/builtins: `printf`. Direct includes: `#include <stdio.h>`. Named data structures visible in the file: `test`.

## Control Flow
Control-flow shape: if x6, switch x1, for x3, return x11. Diagnostic anchors are attached directly to the operations that should trigger the analyzer, so execution is meant to reach those statements on the intended path.

## Dependencies
Header dependencies are only what the file includes directly: `#include <stdio.h>`. Test-harness dependencies are expressed with dg directives such as `dg-warning`, `dg-warning`, `dg-warning`, `dg-bogus`, `dg-warning`.

## Integration Points
Integration is through the GCC testsuite harness: the source is compiled under the specified options, and the analyzer output is matched against inline dg expectations attached to this reduced example.

## Risks
The main maintenance risk is diagnostic drift: wording, caret locations, path formatting, or event counts may change even if the underlying analyzer behavior stays correct. Because the file carries `dg-bogus` expectations, regressions may reappear as false positives if state merging, purity inference, or target-specific lowering changes. Existing `xfail` markers show known instability or incomplete precision, so report updates need care to avoid converting expected debt into accidental pass/fail noise.

## Test/Build Signals
The file has 12 dg directives/expectation lines, including 6 warning matchers, 5 note/path matchers, and 1 bogus guards. Positive build signal: the analyzer should emit the inline warning(s) named in the source. Negative build signal: diagnostics named by `dg-bogus` must stay absent.
