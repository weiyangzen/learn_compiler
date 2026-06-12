# Research: sources/gcc/gcc/selftest-json.h

## Purpose
`selftest-json.h` declares JSON-specific helper assertions for GCC's selftest framework and provides convenience macros that automatically attach `SELFTEST_LOCATION` to failures. It is the test-facing API for the implementation in `selftest-json.cc`.

## Important APIs/Data Structures
- Declares the function helpers `assert_json_string_eq`, `expect_json_object`, `expect_json_object_with_property`, `assert_json_int_property_eq`, `expect_json_object_with_object_property`, `expect_json_object_with_array_property`, `expect_json_object_with_string_property`, and `assert_json_string_property_eq`.
- Defines convenience macros:
  - `ASSERT_JSON_STRING_EQ`
  - `ASSERT_JSON_INT_PROPERTY_EQ`
  - `EXPECT_JSON_OBJECT_WITH_OBJECT_PROPERTY`
  - `EXPECT_JSON_OBJECT_WITH_ARRAY_PROPERTY`
  - `EXPECT_JSON_OBJECT_WITH_STRING_PROPERTY`
  - `ASSERT_JSON_STRING_PROPERTY_EQ`
- Uses the JSON type hierarchy from `json.h`; the API is based on `json::value` plus typed subclasses returned after assertions.

## Control Flow
- The header itself has no runtime control flow.
- The macros wrap function calls with `SELFTEST_LOCATION`, ensuring test authors get location-rich failures without manually threading a `location` object through every call site.
- All declarations are guarded by `#if CHECKING_P`, matching the implementation's test-only lifecycle.

## Dependencies
- Directly includes `json.h`.
- Implicitly depends on the selftest environment for `location`, `SELFTEST_LOCATION`, and the checking-build macro `CHECKING_P`.
- Uses include guards to keep the header idempotent.

## Integration Points
- Included by GCC selftests that need structured JSON assertions.
- Couples directly to `selftest-json.cc`, which provides the function bodies.
- Bridges GCC's generic selftest framework and the JSON utility layer so tests can express schema/value checks in one line.

## Risks
- The macros are thin wrappers, so type or namespace mismatches surface at compile time; this is good for safety but leaves little abstraction if the underlying selftest API changes.
- Because everything is `CHECKING_P`-guarded, accidental use from non-checking code paths would fail to compile or disappear depending on inclusion context.

## Test/Build Signals
- Successful compilation in checking builds confirms the declarations, macros, and JSON type references are coherent.
- The macros improve test signal quality by preserving the call-site location automatically.
- Production builds should omit all of this API, so no runtime signal exists outside selftest-enabled configurations.
