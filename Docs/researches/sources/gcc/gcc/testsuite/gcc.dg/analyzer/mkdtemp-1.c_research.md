# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/mkdtemp-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.dg/analyzer/mkdtemp-1.c` exercises the analyzer's model of temporary-file template APIs. The test distinguishes correct mutable templates from bad string literals, missing `XXXXXX` suffixes, or malformed suffix lengths, with expected diagnostics `'mkdtemp' on a string literal \\\[STR30-C\\\], 'mkdtemp' on a string literal \\\[STR30-C\\\], 'mkdtemp' on a string literal \\\[STR30-C\\\], 'mkdtemp' template string does not end with 'XXXXXX', bogus:leak`.

## Important APIs/Data Structures
Defined entry points/helpers: `void test_passthrough (char *s) {`, `void test_string_literal_correct_placeholder (void) {`, `void test_string_literal_missing_placeholder (void) {`, `void test_string_literal_empty (void) {`, `void test_correct (void) {`, `void test_correct_minimal (void) {`. Important called APIs/builtins: `mkdtemp`, `__analyzer_eval`, `populate`. Direct includes: `#include <stdio.h>`, `#include <stdlib.h>`, `#include <errno.h>`, `#include "analyzer-decls.h"`.

## Control Flow
Control-flow shape: if x2, return x1. Diagnostic anchors are attached directly to the operations that should trigger the analyzer, so execution is meant to reach those statements on the intended path.

## Dependencies
Header dependencies are only what the file includes directly: `#include <stdio.h>`, `#include <stdlib.h>`, `#include <errno.h>`, `#include "analyzer-decls.h"`. Test-harness dependencies are expressed with dg directives such as `dg-additional-options`, `dg-warning`, `dg-message`, `dg-warning`, `dg-warning`.

## Integration Points
Integration is through the GCC testsuite harness: the source is compiled under the specified options, and the analyzer output is matched against inline dg expectations attached to this reduced example.

## Risks
The main maintenance risk is diagnostic drift: wording, caret locations, path formatting, or event counts may change even if the underlying analyzer behavior stays correct. Because the file carries `dg-bogus` expectations, regressions may reappear as false positives if state merging, purity inference, or target-specific lowering changes.

## Test/Build Signals
The file has 15 dg directives/expectation lines, including 12 warning matchers, 1 note/path matchers, and 1 bogus guards. Positive build signal: the analyzer should emit the inline warning(s) named in the source. Negative build signal: diagnostics named by `dg-bogus` must stay absent.
