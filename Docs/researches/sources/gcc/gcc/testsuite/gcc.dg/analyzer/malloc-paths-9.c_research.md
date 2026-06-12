# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/malloc-paths-9.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.dg/analyzer/malloc-paths-9.c` is a GCC analyzer regression focused on heap state tracking. It drives allocation, free, leak, NULL-result, or realloc-style scenarios and anchors the expected outcome with `double-'free' of 'ptr', double-'free' of 'ptr', leak of 'ptr', dereference of possibly-NULL 'ptr'`.

## Important APIs/Data Structures
Defined entry points/helpers: `void test_1 (void) {`, `void test_2 (int x, int y) {`, `int test_3 (int x, int y) {`. Important called APIs/builtins: `free`, `malloc`, `branch`, `at`, `from`. Direct includes: `#include <stdlib.h>`.

## Control Flow
Control-flow shape: if x13, return x6. Diagnostic anchors are attached directly to the operations that should trigger the analyzer, so execution is meant to reach those statements on the intended path.

## Dependencies
Header dependencies are only what the file includes directly: `#include <stdlib.h>`. Test-harness dependencies are expressed with dg directives such as `dg-additional-options`, `dg-enable-nn-line-numbers`, `dg-warning`, `dg-begin-multiline-output`, `dg-end-multiline-output`.

## Integration Points
Integration is through the GCC testsuite harness: the source is compiled under the specified options, and the analyzer output is matched against inline dg expectations attached to this reduced example.

## Risks
The main maintenance risk is diagnostic drift: wording, caret locations, path formatting, or event counts may change even if the underlying analyzer behavior stays correct.

## Test/Build Signals
The file has 23 dg directives/expectation lines, including 7 warning matchers, 0 note/path matchers, and 0 bogus guards. Positive build signal: the analyzer should emit the inline warning(s) named in the source.
