# Research: sources/cmake/Utilities/cmcppdap/src/rapid_json_serializer.h

## Purpose
This header declares the RapidJSON-backed serializer/deserializer pair that implements the generic dap JSON interfaces. It defines the public surface that the rest of cppdap uses without depending on RapidJSON details directly.

## Important APIs/Data Structures
The main declarations are `dap::json::RapidDeserializer` and `dap::json::RapidSerializer`. The header exposes overloads for dap primitive types, `object`, `any`, arrays, `optional`, `variant`, custom serialized types, `field()` accessors, `count()`, `array()`, `object()`, `dump()`, and `remove()`. Internally it stores either a `rapidjson::Document*` root or a `rapidjson::Value*` child view plus an allocator reference.

## Control Flow
The header itself is declarative, but it defines the dispatch shape used by template overload resolution. Calls from generic dap code first bind to these concrete overloads or to the base `dap::Serializer`/`dap::Deserializer` templates re-exposed here, then the `.cpp` implementation performs actual JSON traversal.

## Dependencies
It includes `dap/protocol.h`, `dap/serialization.h`, `dap/types.h`, and `rapidjson/document.h`. The template helpers depend on `TypeOf<T>::has_custom_serialization` and the dap container abstractions.

## Integration Points
Any code that aliases `dap::json::Serializer` or `dap::json::Deserializer` can use this backend as the concrete JSON transport. `session.cpp` is the most important consumer, while user-defined `TypeInfo` implementations and generated protocol tables rely on the base-class callback contracts declared here.

## Risks
The header exposes RapidJSON types in inline methods and private storage, so backend substitution would require recompilation and potentially signature changes. Because it un-hides base overloads with templates, subtle overload-selection regressions are possible if the dap core type traits change.

## Test/Build Signals
Build success requires RapidJSON headers and consistent dap serialization interfaces. Indirect runtime validation comes from session and typeinfo round-trip tests in this subset.
