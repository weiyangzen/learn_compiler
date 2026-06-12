# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/malloc-paths-10.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.dg/analyzer/malloc-paths-10.c` is a GCC analyzer regression focused on heap state tracking. It drives allocation, free, leak, NULL-result, or realloc-style scenarios and anchors the expected outcome with `1 processed enode, UNKNOWN, UNKNOWN`.

## Important APIs/Data Structures
Defined entry points/helpers: `void test (int flag) {`. Important called APIs/builtins: `__analyzer_eval`, `__analyzer_dump_exploded_nodes`. Direct includes: `#include <stdlib.h>`, `#include "analyzer-decls.h"`.

## Control Flow
Control-flow shape: if x2. Diagnostic anchors are attached directly to the operations that should trigger the analyzer, so execution is meant to reach those statements on the intended path.

## Dependencies
Header dependencies are only what the file includes directly: `#include <stdlib.h>`, `#include "analyzer-decls.h"`. Test-harness dependencies are expressed with dg directives such as `dg-warning`, `dg-warning`, `dg-warning`.

## Integration Points
Integration is through the GCC testsuite harness: the source is compiled under the specified options, and the analyzer output is matched against inline dg expectations attached to this reduced example.

## Risks
The main maintenance risk is diagnostic drift: wording, caret locations, path formatting, or event counts may change even if the underlying analyzer behavior stays correct.

## Test/Build Signals
The file has 3 dg directives/expectation lines, including 3 warning matchers, 0 note/path matchers, and 0 bogus guards. Positive build signal: the analyzer should emit the inline warning(s) named in the source.
