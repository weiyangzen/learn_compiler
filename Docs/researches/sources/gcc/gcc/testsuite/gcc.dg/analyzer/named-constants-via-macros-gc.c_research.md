# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/named-constants-via-macros-gc.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.dg/analyzer/named-constants-via-macros-gc.c` validates analyzer named-constant discovery rather than runtime semantics. It feeds constants from enums, macros, or command-line definitions into `__analyzer_dump_named_constant` and expects `named constant 'O_ACCMODE' has value '42', named constant 'O_RDONLY' has value '1', named constant 'O_WRONLY' has value '8', named constant 'UNKNOWN' has unknown value`.

## Important APIs/Data Structures
Defined entry points/helpers: `void test_sm_fd_constants (void) {`, `void test_unknown (void) {`. Important called APIs/builtins: `__analyzer_dump_named_constant`. Direct includes: `#include "analyzer-decls.h"`.

## Control Flow
Diagnostic anchors are attached directly to the operations that should trigger the analyzer, so execution is meant to reach those statements on the intended path.

## Dependencies
Header dependencies are only what the file includes directly: `#include "analyzer-decls.h"`. Test-harness dependencies are expressed with dg directives such as `dg-additional-options`, `dg-warning`, `dg-warning`, `dg-warning`, `dg-warning`.

## Integration Points
This file integrates with the analyzer's introspection hooks through `__analyzer_dump_named_constant`, so the effective output depends on front-end constant collection rather than runtime execution.

## Risks
The main maintenance risk is diagnostic drift: wording, caret locations, path formatting, or event counts may change even if the underlying analyzer behavior stays correct.

## Test/Build Signals
The file has 5 dg directives/expectation lines, including 4 warning matchers, 0 note/path matchers, and 0 bogus guards. Positive build signal: the analyzer should emit the inline warning(s) named in the source.
