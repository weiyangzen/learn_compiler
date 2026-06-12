# Research: sources/gcc/gcc/selftest-json.cc

## Purpose
`selftest-json.cc` implements assertion helpers for GCC selftests that inspect JSON values. The helpers turn repetitive runtime type/property checks into concise test assertions while ensuring the entire file disappears from production builds via `#if CHECKING_P`.

## Important APIs/Data Structures
- `assert_json_string_eq(...)` verifies that a `json::value` is a `json::string` with an expected payload.
- `expect_json_object(...)` asserts non-null object type and returns a `const json::object *`.
- `expect_json_object_with_property(...)` asserts a named property exists and returns its `json::value`.
- `assert_json_int_property_eq(...)` verifies an object property is a `json::integer_number` with a specific `long` value.
- `expect_json_object_with_object_property(...)`, `expect_json_object_with_array_property(...)`, and `expect_json_object_with_string_property(...)` are typed accessors for nested object, array, and string properties.
- `assert_json_string_property_eq(...)` combines property lookup and string-equality checking.
- All helpers operate inside `namespace selftest` and use the `location` object plus `ASSERT_*_AT` macros from GCC's selftest infrastructure.

## Control Flow
- Every function follows the same pattern: validate non-null/type invariants using selftest assertion macros, cast the `json::value` to the expected subtype, and either return the subtype pointer or verify scalar contents.
- `expect_json_object_with_property()` is the central building block: most other functions call it first, then perform a more specific kind check and extraction.
- Because failures happen through assertion macros, normal control flow only continues on valid JSON shapes; invalid test inputs abort the test immediately with location-aware diagnostics.

## Dependencies
- Includes GCC core/selftest support: `diagnostic.h`, `selftest.h`, and the companion declarations in `selftest-json.h`.
- Uses the JSON model exposed through `json::value`, `json::object`, `json::array`, `json::string`, and `json::integer_number`.
- Entire implementation is guarded by `CHECKING_P`, so it depends on a checking-enabled build configuration.

## Integration Points
- Designed to be consumed by GCC selftest code that validates JSON emitters, diagnostics, or serialization output.
- Implements the function declarations and macro-backed assertions exposed in `selftest-json.h`.
- The helpers standardize JSON expectation style across tests, making failures report through the common selftest framework.

## Risks
- The code assumes non-null `value` in `assert_json_string_eq()` before dereferencing `value->get_kind()`, unlike some other helpers that assert non-null first; tests passing null here would fail less gracefully.
- Assertions are strict about JSON kinds, so any schema drift in producer code requires coordinated test updates.
- Because the helpers are test-only, integration risk is low for production binaries but high for selftest brittleness if JSON layouts evolve frequently.

## Test/Build Signals
- `#if CHECKING_P` is the main build signal: these helpers exist only in checking builds and are expected to compile away entirely otherwise.
- The use of `ASSERT_*_AT` macros means failing tests produce source-location-aware diagnostics.
- There are no tests in this file itself; signal comes from any selftests that include `selftest-json.h` and exercise JSON-producing code paths.
