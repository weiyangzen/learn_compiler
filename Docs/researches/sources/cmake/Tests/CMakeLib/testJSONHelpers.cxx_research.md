# Research: sources/cmake/Tests/CMakeLib/testJSONHelpers.cxx

## Purpose
Comprehensive unit test for `cmJSONHelpers`, covering primitive extraction, required/optional fields, objects, vectors, maps, filters, inheritance, and error propagation through `cmJSONState`.

## Important APIs/Data Structures
- Fixture structs `ObjectStruct` and `InheritedStruct`.
- `ErrorMessages` namespace building reusable error-generator callbacks.
- `cmJSONHelperBuilder` aliases for `Int`, `UInt`, `Bool`, `String`, `Vector`, `Map`, `Optional`, and required wrappers.
- Test functions from `testInt()` through `testFilteredObject()`.

## Control Flow
- Declares reusable helper builders and error callbacks up front.
- Each test constructs `Json::Value` inputs, applies a helper, and checks both the extracted C++ value and any resulting `cmJSONState` errors.
- Object tests cover inheritance and strict/no-extra-field behavior.
- Collection tests cover vectors, maps, filtering, optionals, required fields, and filtered objects.
- `testJSONHelpers()` aggregates the suite through `runTests()`.

## Dependencies
- Includes `cmJSONHelpers.h`, `cmJSONState.h`, bundled JsonCpp value types, `cm::optional`, string-view helpers, and `testCommon.h`.

## Integration Points
- Central contract suite for JSON-to-C++ helper builders likely used by several parser subsystems, including resource specs and presets.
- Error-state checks show that diagnostics are part of the supported behavior, not just parsing success/failure.

## Risks
- Wide coverage means API or diagnostic policy changes can trigger many fixture edits.
- Error callback wording is locally generated, so the test validates helper invocation flow more than final end-user message text from higher layers.

## Test/Build Signals
- Aggregated under `CMakeLibTests`.
- One of the broader helper-library suites in the listed set, with explicit success and error-path coverage.
