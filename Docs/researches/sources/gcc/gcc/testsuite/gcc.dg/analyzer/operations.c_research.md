# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/operations.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.dg/analyzer/operations.c` checks analyzer reasoning over arithmetic/relational operations. The file intentionally probes what comparisons the symbolic engine can already prove, as shown by `TRUE, TRUE, UNKNOWN, TRUE`.

## Important APIs/Data Structures
Defined entry points/helpers: `void test (int i, int j) {`. Important called APIs/builtins: `__analyzer_eval`, `TODO`. Direct includes: `#include "analyzer-decls.h"`.

## Control Flow
Control-flow shape: if x1, do x5. Diagnostic anchors are attached directly to the operations that should trigger the analyzer, so execution is meant to reach those statements on the intended path.

## Dependencies
Header dependencies are only what the file includes directly: `#include "analyzer-decls.h"`. Test-harness dependencies are expressed with dg directives such as `dg-warning`, `dg-warning`, `dg-warning`, `dg-warning`, `dg-warning`.

## Integration Points
Integration is through analyzer-specific builtin hooks from `analyzer-decls.h` and the corresponding state-machine or summary logic in the analyzer.

## Risks
The main maintenance risk is diagnostic drift: wording, caret locations, path formatting, or event counts may change even if the underlying analyzer behavior stays correct. Existing `xfail` markers show known instability or incomplete precision, so report updates need care to avoid converting expected debt into accidental pass/fail noise.

## Test/Build Signals
The file has 12 dg directives/expectation lines, including 12 warning matchers, 0 note/path matchers, and 0 bogus guards. Positive build signal: the analyzer should emit the inline warning(s) named in the source.
