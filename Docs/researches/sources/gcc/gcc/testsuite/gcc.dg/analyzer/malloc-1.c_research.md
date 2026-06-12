# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/malloc-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.dg/analyzer/malloc-1.c` is a GCC analyzer regression focused on heap state tracking. It drives allocation, free, leak, NULL-result, or realloc-style scenarios and anchors the expected outcome with `double-'free' of 'ptr', double-'free' of 'ptr', double-'free' of 'ptr', dereference of possibly-NULL 'ptr' \\\[CWE-690\\\], bogus:leak of '<unknown>', bogus:leak of 'tmp.m_ptr'`.

## Important APIs/Data Structures
Defined entry points/helpers: `void test_1 (void) {`, `void test_2 (void *ptr) {`, `void test_2a (void *ptr) {`, `int test_5 (int *ptr) {`, `void test_6 (void *ptr) {`, `void test_7 (void) {`. Important called APIs/builtins: `malloc`, `free`, `__builtin_memset`, `foo`, `bar`, `might_take_ownership`, `__builtin_free`, `cant_free`. Direct includes: `#include <stdlib.h>`. Named data structures visible in the file: `coord`, `link`.

## Control Flow
Control-flow shape: if x26, for x4, while x2, goto x4, return x40. Diagnostic anchors are attached directly to the operations that should trigger the analyzer, so execution is meant to reach those statements on the intended path. `goto`-based cleanup/dispatch is part of the reduced shape and is relevant to state merging. The loop body is deliberately non-terminating or hard to summarize, which is the feature under test rather than an accident.

## Dependencies
Header dependencies are only what the file includes directly: `#include <stdlib.h>`. Test-harness dependencies are expressed with dg directives such as `dg-require-effective-target`, `dg-warning`, `dg-warning`, `dg-warning`, `dg-warning`.

## Integration Points
Integration is through the GCC testsuite harness: the source is compiled under the specified options, and the analyzer output is matched against inline dg expectations attached to this reduced example.

## Risks
The main maintenance risk is diagnostic drift: wording, caret locations, path formatting, or event counts may change even if the underlying analyzer behavior stays correct. Because the file carries `dg-bogus` expectations, regressions may reappear as false positives if state merging, purity inference, or target-specific lowering changes. Existing `xfail` markers show known instability or incomplete precision, so report updates need care to avoid converting expected debt into accidental pass/fail noise.

## Test/Build Signals
The file has 77 dg directives/expectation lines, including 47 warning matchers, 22 note/path matchers, and 6 bogus guards. Positive build signal: the analyzer should emit the inline warning(s) named in the source. Negative build signal: diagnostics named by `dg-bogus` must stay absent.
