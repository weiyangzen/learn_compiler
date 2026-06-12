# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/pattern-test-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.dg/analyzer/pattern-test-2.c` is a pattern-checker test rather than a normal bug-finding regression. It ensures the custom pattern checker recognizes selected boolean forms and emits `pattern match on 'ptr != 0', pattern match on 'ptr == 0', pattern match on 'p != 0', pattern match on 'p == 0 | q == 0 != 0'`.

## Important APIs/Data Structures
Defined entry points/helpers: `void test1(void *ptr) { if (ptr) {`, `void test_2 (void *p, void *q) {`, `void test_3 (void *p, void *q) {`. Important called APIs/builtins: `foo`, `bar`.

## Control Flow
Control-flow shape: if x3, return x2. Diagnostic anchors are attached directly to the operations that should trigger the analyzer, so execution is meant to reach those statements on the intended path.

## Dependencies
Test-harness dependencies are expressed with dg directives such as `dg-additional-options`, `dg-warning`, `dg-warning`, `dg-line`, `dg-warning`.

## Integration Points
Integration is through the GCC testsuite harness: the source is compiled under the specified options, and the analyzer output is matched against inline dg expectations attached to this reduced example.

## Risks
The main maintenance risk is diagnostic drift: wording, caret locations, path formatting, or event counts may change even if the underlying analyzer behavior stays correct.

## Test/Build Signals
The file has 11 dg directives/expectation lines, including 8 warning matchers, 0 note/path matchers, and 0 bogus guards. Positive build signal: the analyzer should emit the inline warning(s) named in the source.
