# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/null-terminated-strings-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.dg/analyzer/null-terminated-strings-1.c` exercises the analyzer's null-terminated-string reasoning using `__analyzer_get_strlen`. It mixes terminated, unterminated, partially initialized, and symbolic buffers and expects `TRUE, stack-based buffer over-read, TRUE, TRUE, bogus:UNKNOWN, bogus:UNKNOWN`.

## Important APIs/Data Structures
Defined entry points/helpers: `void test_terminated (void) {`, `void test_unterminated (void) {`, `void test_embedded_nuls (void) {`, `void test_before_start_of_buffer (void) {`, `void test_after_end_of_buffer (void) {`, `void test_fully_initialized_but_unterminated (void) {`. Important called APIs/builtins: `__analyzer_get_strlen`, `__analyzer_eval`, `__builtin_malloc`, `__builtin_memcpy`, `__builtin_strlen`, `__builtin_memset`, `TODO`, `__analyzer_describe`. Direct includes: `#include "analyzer-decls.h"`.

## Control Flow
Control-flow shape: if x4, for x15, while x7, return x8. Diagnostic anchors are attached directly to the operations that should trigger the analyzer, so execution is meant to reach those statements on the intended path.

## Dependencies
Header dependencies are only what the file includes directly: `#include "analyzer-decls.h"`. Test-harness dependencies are expressed with dg directives such as `dg-warning`, `dg-warning`, `dg-message`, `dg-message`, `dg-warning`.

## Integration Points
Integration is through analyzer-specific builtin hooks from `analyzer-decls.h` and the corresponding state-machine or summary logic in the analyzer.

## Risks
The main maintenance risk is diagnostic drift: wording, caret locations, path formatting, or event counts may change even if the underlying analyzer behavior stays correct. Because the file carries `dg-bogus` expectations, regressions may reappear as false positives if state merging, purity inference, or target-specific lowering changes. Existing `xfail` markers show known instability or incomplete precision, so report updates need care to avoid converting expected debt into accidental pass/fail noise.

## Test/Build Signals
The file has 37 dg directives/expectation lines, including 27 warning matchers, 8 note/path matchers, and 2 bogus guards. Positive build signal: the analyzer should emit the inline warning(s) named in the source. Negative build signal: diagnostics named by `dg-bogus` must stay absent.
