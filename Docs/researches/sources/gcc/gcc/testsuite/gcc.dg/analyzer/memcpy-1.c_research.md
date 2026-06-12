# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/memcpy-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.dg/analyzer/memcpy-1.c` checks the analyzer's summary of `memcpy` and related builtins/function pointers. The test uses many small scenarios to confirm return-value identity and data propagation, surfacing `TRUE, TRUE, TRUE, TRUE`.

## Important APIs/Data Structures
Defined entry points/helpers: `static memcpy_t __attribute__((noinline)) get_memcpy (void) {`, `void test_2 (int i) {`, `void test_2a (int i) {`, `void test_2b (int i) {`, `void test_3 (void *src, size_t n) {`, `void test_3b (void *src, size_t n) {`. Important called APIs/builtins: `__analyzer_eval`, `memcpy`, `get_memcpy`, `fn`, `__memcpy_chk`, `memset`, `test_1`, `test_1a`. Direct includes: `#include <string.h>`, `#include "analyzer-decls.h"`.

## Control Flow
Control-flow shape: for x1, return x4. Diagnostic anchors are attached directly to the operations that should trigger the analyzer, so execution is meant to reach those statements on the intended path.

## Dependencies
Header dependencies are only what the file includes directly: `#include <string.h>`, `#include "analyzer-decls.h"`. Test-harness dependencies are expressed with dg directives such as `dg-warning`, `dg-warning`, `dg-warning`, `dg-warning`, `dg-warning`.

## Integration Points
Integration is through analyzer-specific builtin hooks from `analyzer-decls.h` and the corresponding state-machine or summary logic in the analyzer.

## Risks
The main maintenance risk is diagnostic drift: wording, caret locations, path formatting, or event counts may change even if the underlying analyzer behavior stays correct.

## Test/Build Signals
The file has 38 dg directives/expectation lines, including 38 warning matchers, 0 note/path matchers, and 0 bogus guards. Positive build signal: the analyzer should emit the inline warning(s) named in the source.
