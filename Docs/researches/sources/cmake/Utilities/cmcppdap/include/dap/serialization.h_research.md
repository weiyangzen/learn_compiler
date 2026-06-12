# Research: sources/cmake/Utilities/cmcppdap/include/dap/serialization.h

## Purpose
This header defines the abstraction layer between typed DAP objects and structured storage. `Deserializer`, `Serializer`, and `FieldSerializer` are the core interfaces that JSON backends implement.

## Important APIs/Data Structures
- `Field`: `{ name, offset, type }` descriptor used by generated struct metadata.
- `class Deserializer`: primitive overloads for `boolean`, `integer`, `number`, `string`, `object`, `any`, plus generic helpers for arrays, optionals, variants, and typed fields.
- `class Serializer`: mirror interface for writing primitives, arrays, objects, optionals, variants, and `any`.
- `class FieldSerializer`: callback interface used while serializing object fields.
- `Serializer::get_any_type()` / `get_any_val()`: privileged accessors that let backends serialize custom values stored inside `dap::any`.

## Control Flow
1. Concrete backends implement primitive/object traversal methods.
2. Template helpers delegate custom types through `TypeOf<T>::type()->serialize()` and `deserialize()`.
3. Array helpers size the destination from `count()` and walk elements through callback-based traversal.
4. Optional serialization removes absent fields; optional deserialization treats failed inner decode as "leave empty" and still returns `true`.
5. Variant serialization/deserialization simply forwards through the underlying `any` storage.

## Dependencies
- `typeof.h`, `types.h`.
- `cstddef` for `ptrdiff_t`.
- `<type_traits>` for SFINAE gating.

## Integration Points
- JSON backends in `src/*json_serializer*` subclass these interfaces.
- `typeof.h` macros emit field loops that call `Deserializer::field()` and `FieldSerializer::field()`.
- `session` and protocol types depend on these hooks indirectly through `TypeInfo`.

## Risks
- `Deserializer::deserialize(optional<T>*)` swallows inner decode failure and returns success, so type mismatches on optional fields degrade to silent omission.
- Variant support depends on `dap::any`; incorrect `any` metadata leaks through as runtime serialization failures.
- Backends must honor `remove()` semantics correctly or optionals will serialize as null/stale fields instead of being omitted.

## Test/Build Signals
- [json_serializer_test.cpp](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmcppdap/src/json_serializer_test.cpp) exercises object, array, embedded-struct, empty-object, and null-field behavior through this abstraction.
- Backend-specific tests compile these template paths for multiple storage implementations.
