# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/sarif-path-role.c

## Purpose
This file is a GCC static analyzer regression test. It concentrates on `sarif path role`. The harness mode is driven by `compile`.

## Important APIs and data structures
Defined entry points/helpers include `test_1`. The exercised APIs are ordinary calls such as `test_1`, `malloc`, `free`. Header dependencies visible in the source are `<stdlib.h>`, `"sarif-path-role.h"`. State is mostly carried through scalars, pointers, and temporary expressions rather than custom aggregates.

## Control flow
Control is partitioned across helper routines `test_1`. The interesting path is whatever code shape causes the expected dump pattern, successful compile, or runtime instrumentation behavior.

## Dependencies
The file depends on compile-time headers `<stdlib.h>`, `"sarif-path-role.h"`, harness-supplied compiler flags `" -fno-diagnostics-json-formatting -fdiagnostics-format=sarif-file"`. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is the analyzer diagnostics pipeline: the source encodes the paths that should produce warnings, `dg-bogus` suppressions, or explanatory `dg-message` breadcrumbs. `dg-final` checks make the file sensitive to post-pass dumps, so the integration boundary includes GCC internal pass naming and emitted dump text.

## Risks
The dominant risk is analyzer false-positive or false-negative churn when path exploration, state merging, or ownership modeling changes. Tree-dump assertions are especially fragile because harmless pass refactoring can rename dumps or alter statement spelling.

## Test/build signals
- Harness action: compile.
- Additional compiler options: " -fno-diagnostics-json-formatting -fdiagnostics-format=sarif-file".
- Skip conditions: "requires hosted libstdc++ for stdlib malloc" { ! hostedlib.
