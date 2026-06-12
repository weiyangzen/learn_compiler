# Research: sources/cmake/Utilities/cmcppdap/src/null_json_serializer.h

## Purpose
This header declares `NullDeserializer`, a degenerate `Deserializer` implementation representing "missing field" rather than concrete JSON data.

## Important APIs/Data Structures
- `struct NullDeserializer : dap::Deserializer`
- Static singleton `instance`
- All primitive, array, field, and object operations return failure; `count()` returns `0`.

## Control Flow
When a backend cannot find an object member, it can invoke the caller's field callback with `NullDeserializer::instance`. The caller's higher-level logic then decides whether absence is acceptable.

## Dependencies
- `dap/protocol.h`, `dap/serialization.h`, `dap/types.h`

## Integration Points
- Used by JsonCpp and nlohmann backends for missing-field handling.
- Works with `Deserializer::deserialize(optional<T>*)`, which interprets failure as "leave optional empty".

## Risks
- The design is intentionally asymmetrical: missing required fields fail hard, while missing optional fields silently disappear. Consumers need to know that distinction is encoded above this layer, not here.

## Test/Build Signals
- No direct unit test in the subset.
- Behavior is covered indirectly through serializer round-trip tests that omit optional fields.
