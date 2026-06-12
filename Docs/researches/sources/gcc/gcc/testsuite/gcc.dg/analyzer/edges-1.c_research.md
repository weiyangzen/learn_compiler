# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/edges-1.c

## Purpose
This file is a GCC analyzer testsuite input focused on CFG edge handling and analyzer path splitting/merging behavior. It encodes the scenario through `test_1`, `test_2`, `__attribute__`, `test_3`. The expected signal is expressed through diagnostics such as `"leak of FILE 'fp'" "warning"`; `"leak of FILE 'fp'"`; `"leak of FILE 'fp'"`; `""`; `""`.

## Important APIs/Data Structures
Defined functions: `test_1`, `test_2`, `__attribute__`, `test_3`. Named data structures/types: `struct FILE`, `typedef FILE`. Notable called APIs/builtins: `fopen`, `fclose`, `foo`, `bar`, `called_by_test_3`.

## Control Flow
The scenario is split across 4 defined functions, led by `test_1`, `test_2`, `__attribute__`, `test_3`. Control flow uses 6 `if` constructs, 1 `while` construct to force distinct analyzer states. Resource-release calls are intentionally placed on only some paths so the analyzer must distinguish safe and leaking executions.

## Dependencies
The file is largely self-contained and depends mainly on the analyzer-aware testsuite harness.

## Integration Points
DejaGnu expectations are attached inline through `dg-warning`, `dg-message`, `dg-bogus` directives. The file exercises library summary integration instead of purely local symbolic execution.

## Risks
Primary regression risk is loss of precision around resource leak, which would show up as missing warnings, changed note paths, or new false positives. `dg-bogus` expectations mean over-reporting is a first-class failure mode. Library summary drift would directly affect the expected analyzer state transitions.

## Test/Build Signals
dg-warning: `"leak of FILE 'fp'" "warning"`; `"leak of FILE 'fp'"`; `"leak of FILE 'fp'"`. dg-message: `"when 'fp' is non-NULL"`; `"when 'flag == 0'" "branch event"`; `"when 'flag == 0'"`; `"when 'flag == 0'"`. dg-bogus: `""`; `""`; `""`.
