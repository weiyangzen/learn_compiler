# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/known-fns-1.c

## Purpose
This analyzer test exercises modeling of known functions: deterministic return values and bifurcating copy-like functions with success and failure semantics. It ensures the analyzer can reason about post-call state for built-in or plugin-specified known-function summaries.

## Important APIs/Data Structures
`returns_42` is an abstract known function expected to produce a constant value. `attempt_to_copy` is a modeled copy routine with success/failure effects on destination memory. `__analyzer_eval` and `__analyzer_dump_path` from `analyzer-decls.h` are the key observation APIs. `struct coord` is used to verify field-wise state after copying.

## Control Flow
`test_1` calls `returns_42` and checks the value path-insensitively. `test_copy_success` and `test_copy_failure` branch on `attempt_to_copy` to force the analyzer onto success and failure paths. `test_copy_2` uses both branches to prove that destination fields retain old values on failure and become source values on success.

## Dependencies
The file depends on `../analyzer/analyzer-decls.h` and on analyzer support for known-function summaries. The function bodies are intentionally absent because the analyzer, not normal C semantics, supplies their behavior.

## Integration Points
This testcase sits at the boundary between analyzer core modeling and testsuite expectations. It does not implement a plugin, but it validates the infrastructure that plugins or built-in summaries can hook into.

## Risks
The test assumes specific function summaries for `returns_42` and `attempt_to_copy`. If those summaries change names, semantics, or registration timing, the `TRUE` expectations and failure-path note will fail. Because the bodies are missing, normal compiler analysis alone cannot satisfy the test.

## Test/Build Signals
Compile-time `dg-warning "TRUE"` outputs from `__analyzer_eval` and `dg-message` path dumps are the intended signals. Successful runs show preserved destination state on failure and overwritten state on success.

