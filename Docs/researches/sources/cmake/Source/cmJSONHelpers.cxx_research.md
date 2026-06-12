# Research: sources/cmake/Source/cmJSONHelpers.cxx

## Purpose
Implements the reusable JSON error generators used by CMake's helper-based JSON schema validators.

## Important APIs/Data Structures
- `EXPECTED_TYPE(...)` produces an error callback that uses the current parse-stack key and offending value to build a message.
- `INVALID_STRING`, `INVALID_BOOL`, `INVALID_INT`, and `INVALID_UINT` are typed wrappers.
- `INVALID_NAMED_OBJECT(...)`, `INVALID_OBJECT(...)`, and `INVALID_NAMED_OBJECT_KEY(...)` build object-level error reporters for missing/extra/invalid members.

## Control Flow
The functions are small callback factories. They do not parse JSON directly; instead they are invoked by helper templates in `cmJSONHelpers.h` when schema checks fail. Object errors branch on `RequiredMissing`, `InvalidObject`, `ExtraField`, and `MissingRequired`.

## Dependencies
Depends on `cmJSONHelpers.h`, `cmJSONState`, JsonCpp, and `cmStringAlgorithms`.

## Integration Points
These callbacks are the shared reporting layer used by many JSON schemas, including instrumentation queries and other CMake JSON formats that use `cmJSONHelperBuilder`.

## Risks
Error quality depends on `cmJSONState::parseStack` being maintained correctly by callers. The GCC diagnostic workaround around `INVALID_NAMED_OBJECT` indicates compiler-sensitivity in this closure-heavy code.

## Test/Build Signals
Coverage should validate member-name reporting, extra-field reporting, and type-mismatch messages at both root and nested object levels.
