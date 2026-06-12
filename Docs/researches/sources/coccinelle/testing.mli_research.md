# Research: sources/coccinelle/testing.mli

## Purpose
- This interface exposes the public test-harness entry points for running Coccinelle unit, regression, and parser-debug checks.
- It defines the contract between CLI/front-end code and the concrete implementation in `testing.ml` without exposing the implementation details of scoring or output redirection.

## Important APIs/Data Structures
- Key exported functions are `testone, ctestall, cpptestall, testall, test_spacing, test_okfailed, test_regression_okfailed, compare_with_expected, test_parse_cocci, test_rule_dependencies`.
- The signatures reveal several operational modes: single-test execution, bulk traversal of `tests/`, ok/failed regression handling, expected-output comparison, and parser/dependency debugging.

## Control Flow
- As an interface file it contains no executable flow; the control signal comes from how callers choose among one-test, all-tests, spacing-specific, and regression-specific entry points.
- The type signatures also show that higher-order callbacks are used when traversing test collections, which lets callers inject reporting behavior.

## Dependencies
- Opens `Common`, so callers inherit the shared filename and score-related types defined there.
- Pairs directly with `testing.ml`, which must satisfy the declarations exactly for the build to succeed.

## Integration Points
- Acts as the boundary that other OCaml modules use when invoking test execution or comparison logic.
- Its comments explicitly tie parts of the API to the `tests/` and `tests-big/` directory conventions used throughout the Coccinelle suite.

## Risks
- Because the interface is narrow but central, any signature drift breaks downstream callers immediately at compile time.
- The comments encode directory and artifact conventions (`.res`, `.ok`, `.failed`, `.var`); if the implementation changes those conventions without updating the interface comments, operator expectations will drift.

## Test/Build Signals
- The exported names mention `test`, `ctestall`, `cpptestall`, `compare_with_expected`, and parser/dependency checks, clearly marking this as test infrastructure.
- The file itself is part of the OCaml build contract: successful compilation requires the implementation module to provide every declared symbol.
