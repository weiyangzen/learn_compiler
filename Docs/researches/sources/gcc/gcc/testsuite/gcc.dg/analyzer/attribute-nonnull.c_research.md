# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/attribute-nonnull.c

## Purpose
This file is a GCC analyzer testsuite input focused on nonnull attribute enforcement, including direct calls, pointer calls, and false-positive regression coverage. It encodes the scenario through `test_1`, `test_1a`, `test_1b`, `test_1c`, `test_2a`, `test_2b`, plus 5 more function(s). The expected signal is expressed through diagnostics such as `"use of NULL where non-null expected" "warning"`; `"use of NULL 'p' where non-null expected" "warning"`; `"use of NULL where non-null expected"`; `"use of NULL where non-null expected" "warning"`; `"use of NULL where non-null expected" "warning"`.

## Important APIs/Data Structures
Defined functions: `test_1`, `test_1a`, `test_1b`, `test_1c`, `test_2a`, `test_2b`, `test_2c`, `test_3`, `test_4`, `__attribute__`, `test_5`. Notable called APIs/builtins: `foo`, `bar`, `malloc`, `free`, `get_bar`, `cb`, `test_6`, `__analyzer_eval`, `test_7`. Analyzer-only hooks: `__analyzer_eval`.

## Control Flow
The scenario is split across 11 defined functions, led by `test_1`, `test_1a`, `test_1b`, `test_1c`, `test_2a`, `test_2b`, `test_2c`, `test_3`, plus 3 more helpers.

## Dependencies
Includes: `analyzer-decls.h`, `stdlib.h`. Quoted local/test headers are part of the file contract: `analyzer-decls.h`.

## Integration Points
Analyzer intrinsics in use: `__analyzer_eval`. DejaGnu expectations are attached inline through `dg-warning`, `dg-message` directives. `analyzer-decls.h` supplies test-only analyzer hooks used to assert facts or dump internal state.

## Risks
Primary regression risk is loss of precision around NULL dereference/use, which would show up as missing warnings, changed note paths, or new false positives. Library summary drift would directly affect the expected analyzer state transitions.

## Test/Build Signals
dg-warning: `"use of NULL where non-null expected" "warning"`; `"use of NULL 'p' where non-null expected" "warning"`; `"use of NULL where non-null expected"`; `"use of NULL where non-null expected" "warning"`; `"use of NULL where non-null expected" "warning"`. dg-message: `"argument 1 of 'foo' must be non-null"`; `"argument 1 of 'bar' must be non-null"`; `"\\(1\\) this call could return NULL"`; `"\\(1\\) this call could return NULL"`; `"\\(1\\) this call could return NULL"`.
