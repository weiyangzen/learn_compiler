# Research: sources/cmake/Utilities/cmcppdap/src/typeinfo_test.cpp

## Purpose
This file tests user-defined `TypeInfo` support, especially inheritance-aware serialization. It demonstrates that a derived struct can extend a base struct and still round-trip through the dap JSON/typeinfo pipeline.

## Important APIs/Data Structures
It defines `BaseStruct` and `DerivedStruct` plus `DAP_STRUCT_TYPEINFO` and `DAP_STRUCT_TYPEINFO_EXT` registrations. The test uses `dap::json::Serializer`, `dap::json::Deserializer`, and the generated typeinfo for those user-defined structs.

## Control Flow
The single `TypeInfo, Derived` test populates a `DerivedStruct`, serializes it to JSON, deserializes into a new instance, and asserts that both derived and inherited fields survive the round trip. The test therefore validates field ordering, base-struct extension, and JSON backend cooperation.

## Dependencies
The file includes `dap/typeof.h`, `dap/types.h`, `json_serializer.h`, and GoogleTest/GoogleMock. It relies on both the type metadata system and the active JSON serializer implementation.

## Integration Points
This test is a narrow but important check for the same machinery that generated protocol structs use. It complements `protocol_types.cpp` by proving that non-generated project or user structs can participate in the same runtime type system.

## Risks
Only a simple inheritance case is covered, so more complex hierarchies or optional/variant-heavy user types are untested here. Because the test uses a full JSON round trip, failures can come from either typeinfo or serializer regressions.

## Test/Build Signals
This file is the direct regression signal for `DAP_STRUCT_TYPEINFO_EXT` and inherited field serialization. Passing it confirms that the base/derived metadata composition works end to end.
