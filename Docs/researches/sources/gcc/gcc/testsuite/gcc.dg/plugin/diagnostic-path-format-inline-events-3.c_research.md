# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/diagnostic-path-format-inline-events-3.c

## Purpose
Extends the `inline-events` path-format test to line-numbered output.

## Important APIs/Data Structures
- Types/classes: `boxed_int`.
- Key callable symbols: `missing_location`, `malloc`, `wrapped_free`, `make_boxed_int`, `free_boxed_int`, `test`.

## Control Flow
Each test allocates a boxed object through wrappers, frees it through another wrapper, and then frees it again so the analyzer emits a path-sensitive double-free report. Variants differ only in path rendering and incidental events.

## Dependencies
- Source-level dependencies: `#include <stdlib.h>`.
- Key harness options: `-fdiagnostics-path-format=inline-events -fdiagnostics-show-line-numbers -fdiagnostics-show-caret`.

## Integration Points
- Integration point: this TU is meaningful only when compiled with the matching plugin or diagnostic output mode requested by its `dg-options`.

## Risks
- The test is brittle with respect to diagnostic wording, caret placement, and note ordering; seemingly harmless message refactors can break it.
- The source often does very little by itself; failures may come from plugin registration, output serialization, or test harness post-processing rather than C semantics.

## Test/Build Signals
- Harness mode: `compile`.
- Inline expectations: 1 warnings.
