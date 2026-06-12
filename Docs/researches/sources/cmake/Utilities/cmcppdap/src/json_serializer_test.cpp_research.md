# Research: sources/cmake/Utilities/cmcppdap/src/json_serializer_test.cpp

## Purpose
This file is the main backend-agnostic JSON round-trip test suite. It verifies serialization and deserialization of reflected structs, dynamic objects, embedded structs, arrays, empty objects, and explicit null fields.

## Important APIs/Data Structures
- Test structs with `DAP_STRUCT_TYPEINFO`:
  - `JSONInnerTestObject`
  - `JSONTestObject`
  - `JSONObjectNoFields`
  - `SimpleJSONTestObject`
- Fixture `JSONSerializer` provides reusable helpers for object validation and round-trip tests.
- Uses `dap::json::Serializer`/`Deserializer` aliases from `json_serializer.h`.

## Control Flow
1. The fixture builds canonical objects and runs nested assertions through helper methods.
2. Tests serialize values into backend-selected JSON text, then deserialize them back into typed or dynamic structures.
3. Embedded-array/object tests validate that nested `dap::any` values preserve enough information to reconstruct dynamic containers.
4. Empty object and nulled-field tests check object emission edge cases and optional/null semantics.

## Dependencies
- `json_serializer.h`
- `dap/typeinfo.h`, `dap/typeof.h`
- GoogleTest/GoogleMock

## Integration Points
- Exercises the full stack from `TypeOf` macros through `Serializer`/`Deserializer` implementations.
- Validates that backend aliasing in `json_serializer.h` is sufficient for uniform higher-level use.

## Risks
- The tests note a known limitation: arrays deserialized through `dap::any` become `array<any>` rather than re-inferred concrete arrays.
- Malformed JSON input and backend-specific parse-failure behavior are not covered here.

## Test/Build Signals
- This is the strongest direct signal for JSON reflection correctness in the listed subset.
- Successful runs imply working cooperation among `types.h`, `typeof.h`, `serialization.h`, and the selected backend implementation.
