# Research: sources/cmake/Utilities/cmcppdap/src/nlohmann_json_serializer.h

## Purpose
This header declares the nlohmann-backed concrete implementations of the generic DAP JSON serialization interfaces.

## Important APIs/Data Structures
- `struct NlohmannDeserializer : dap::Deserializer`
- `struct NlohmannSerializer : dap::Serializer`
- Template forwarding helpers re-enable base support for custom reflected structs, arrays, optionals, and variants.
- Internal state stores raw `nlohmann::json*` pointers plus an ownership flag.

## Control Flow
The header defines the concrete API surface only. Consumers construct the backend from text or use the serializer as a mutable JSON sink, while inherited templates handle complex DAP types.

## Dependencies
- `dap/protocol.h`, `dap/serialization.h`, `dap/types.h`
- `nlohmann/json_fwd.hpp`

## Integration Points
- Selected by [json_serializer.h](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmcppdap/src/json_serializer.h) for the default backend path in this subset.
- Implemented in [nlohmann_json_serializer.cpp](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmcppdap/src/nlohmann_json_serializer.cpp).

## Risks
- As in the JsonCpp header, the final templated `field(const std::string&, T*) const` helper appears to call `dap::Deserializer::deserialize(name, v)` instead of the field helper, which would be a compile-time bug if instantiated.
- Raw-pointer ownership is manual, so misuse outside the constructor/destructor contract would be unsafe.

## Test/Build Signals
- Backend-neutral serializer tests exercise this interface when nlohmann is configured.
- Compilation also verifies conformance to the `Deserializer` and `Serializer` abstract interfaces.
