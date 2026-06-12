# Research: sources/cmake/Utilities/cmcppdap/src/nlohmann_json_serializer.cpp

## Purpose
This file implements the `nlohmann::json` backend for DAP serialization and deserialization.

## Important APIs/Data Structures
- `NlohmannDeserializer`
  - text constructor uses `nlohmann::json::parse(..., false)`
  - primitive/object/any overloads
  - `count()`, `array()`, `field()`
- `NlohmannSerializer`
  - primitive/object/any overloads
  - `array()`, `object()`, `remove()`, `dump()`
- `JSON_NOEXCEPTION` is defined before including `<nlohmann/json.hpp>`.

## Control Flow
1. Input text is parsed without exceptions; invalid JSON yields a `json` value that subsequent type checks reject.
2. Deserializers validate concrete JSON categories before assigning DAP wrappers.
3. `deserialize(any*)` maps floats, integers, strings, objects, arrays, booleans, and null into `dap::any`.
4. Missing object fields are serviced by `NullDeserializer::instance`, mirroring other backends.
5. Object serialization uses a nested `FieldSerializer` that erases removed optional fields after callback execution.

## Dependencies
- `nlohmann_json_serializer.h`
- `null_json_serializer.h`
- `<nlohmann/json.hpp>`

## Integration Points
- Default backend selected by [json_serializer.h](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmcppdap/src/json_serializer.h) when `CPPDAP_JSON_NLOHMANN` is defined.
- Cooperates with `TypeInfo` reflection for protocol and test structs.

## Risks
- Parse errors are non-throwing but also not surfaced with rich diagnostics; later `deserialize()` calls simply fail by type check.
- `field()` checks `is_structured()`, which accepts arrays as well as objects in nlohmann terms; subsequent `find()` on non-objects may be subtle behavior to rely on.
- `array()` initializes with `std::vector<int>()` as a quick way to make a JSON array; functional, but semantically opaque.

## Test/Build Signals
- Indirectly validated by [json_serializer_test.cpp](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmcppdap/src/json_serializer_test.cpp) under the nlohmann backend.
