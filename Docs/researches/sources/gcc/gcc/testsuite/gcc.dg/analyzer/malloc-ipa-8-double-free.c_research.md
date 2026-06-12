# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/malloc-ipa-8-double-free.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.dg/analyzer/malloc-ipa-8-double-free.c` is a GCC analyzer regression focused on heap state tracking. It drives allocation, free, leak, NULL-result, or realloc-style scenarios and anchors the expected outcome with `double-'free' of 'ptr' \\\[CWE-415\\\]`.

## Important APIs/Data Structures
Defined entry points/helpers: `void wrapped_free (void *ptr) {`, `boxed_int * make_boxed_int (int i) {`, `void free_boxed_int (boxed_int *bi) {`, `void test (int i) {`. Important called APIs/builtins: `wrapped_malloc`, `free`, `abort`, `malloc`, `at`, `branch`. Direct includes: `#include <stdlib.h>`. Named data structures visible in the file: `boxed_int`.

## Control Flow
Control-flow shape: if x2, return x3. Diagnostic anchors are attached directly to the operations that should trigger the analyzer, so execution is meant to reach those statements on the intended path.

## Dependencies
Header dependencies are only what the file includes directly: `#include <stdlib.h>`. Test-harness dependencies are expressed with dg directives such as `dg-additional-options`, `dg-enable-nn-line-numbers`, `dg-warning`, `dg-begin-multiline-output`, `dg-end-multiline-output`.

## Integration Points
Integration is through the GCC testsuite harness: the source is compiled under the specified options, and the analyzer output is matched against inline dg expectations attached to this reduced example.

## Risks
The main maintenance risk is diagnostic drift: wording, caret locations, path formatting, or event counts may change even if the underlying analyzer behavior stays correct.

## Test/Build Signals
The file has 5 dg directives/expectation lines, including 1 warning matchers, 0 note/path matchers, and 0 bogus guards. Positive build signal: the analyzer should emit the inline warning(s) named in the source.
