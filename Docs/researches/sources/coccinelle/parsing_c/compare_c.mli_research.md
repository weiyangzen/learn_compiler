# Research: sources/coccinelle/parsing_c/compare_c.mli
## Purpose
Defines the public comparison API for validating generated or transformed C output against expected files or original source.

## Important APIs/data structures
- Exposes `compare_result` with four outcome variants.
- Exposes `compare_default`, `compare_to_original`, `exact_compare`, `compare_result_to_string`, and `compare_result_to_bool`.

## Control flow
- No implementation logic here, but the API shape distinguishes parser-aware comparison from exact textual comparison.
- Return type couples a semantic status with raw diff lines.

## Dependencies
- Uses `Common.filename` and `string list`.
- Semantics implicitly depend on parser and diff machinery in the implementation.

## Integration points
- Fits naturally into automated test runners or command-line regression checks.
- Callers can either consume the structured result or reduce it to a boolean/string.

## Risks
- The API exposes multiple comparison modes that differ materially; callers must choose carefully.
- Returning raw diff lines ties consumers to external diff formatting conventions.

## Test/build signals
- Small, stable interface; compile-time integration is straightforward.
- Behavioral coverage depends on regression suites exercising known-failure and not-parsed-correctly scenarios.
