# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/malloc-reuse.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.dg/analyzer/malloc-reuse.c` is a GCC analyzer regression focused on heap state tracking. It drives allocation, free, leak, NULL-result, or realloc-style scenarios and anchors the expected outcome with `FALSE, UNKNOWN, 1 processed enode, 2 processed enodes, bogus:FALSE`.

## Important APIs/Data Structures
Defined entry points/helpers: `void test_1 (void) {`, `void test_2 (void) {`, `void test_two_malloc_sites_same_size (int flag) {`, `void test_two_malloc_sites_different_sizes (int flag) {`. Important called APIs/builtins: `malloc`, `free`, `__analyzer_dump_exploded_nodes`, `__analyzer_eval`. Direct includes: `#include <stdlib.h>`, `#include "analyzer-decls.h"`.

## Control Flow
Control-flow shape: if x4, return x4. Diagnostic anchors are attached directly to the operations that should trigger the analyzer, so execution is meant to reach those statements on the intended path.

## Dependencies
Header dependencies are only what the file includes directly: `#include <stdlib.h>`, `#include "analyzer-decls.h"`. Test-harness dependencies are expressed with dg directives such as `dg-warning`, `dg-warning`, `dg-bogus`, `dg-warning`, `dg-warning`.

## Integration Points
Integration is through the GCC testsuite harness: the source is compiled under the specified options, and the analyzer output is matched against inline dg expectations attached to this reduced example.

## Risks
The main maintenance risk is diagnostic drift: wording, caret locations, path formatting, or event counts may change even if the underlying analyzer behavior stays correct. Because the file carries `dg-bogus` expectations, regressions may reappear as false positives if state merging, purity inference, or target-specific lowering changes. Existing `xfail` markers show known instability or incomplete precision, so report updates need care to avoid converting expected debt into accidental pass/fail noise.

## Test/Build Signals
The file has 5 dg directives/expectation lines, including 4 warning matchers, 0 note/path matchers, and 1 bogus guards. Positive build signal: the analyzer should emit the inline warning(s) named in the source. Negative build signal: diagnostics named by `dg-bogus` must stay absent.
