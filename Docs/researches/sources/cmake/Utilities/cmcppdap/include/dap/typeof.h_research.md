# Research: sources/cmake/Utilities/cmcppdap/include/dap/typeof.h

## Purpose
This header implements the default and generated `TypeOf<T>` reflection system. It provides metadata for primitives, containers, optionals, variants, and protocol structs.

## Important APIs/Data Structures
- `BasicTypeInfo<T>`: default `TypeInfo` implementation for simple types.
- `TypeOf<T>` specializations for `boolean`, `string`, `integer`, `number`, `object`, `any`, `null`, `array<T>`, `variant<...>`, and `optional<T>`.
- Macros:
  - `DAP_OFFSETOF` and `DAP_TYPEOF` for field introspection.
  - `DAP_FIELD` for building `Field` descriptors.
  - `DAP_DECLARE_STRUCT_TYPEINFO`, `DAP_IMPLEMENT_STRUCT_TYPEINFO`, `DAP_IMPLEMENT_STRUCT_TYPEINFO_EXT`, and convenience wrappers for declaring/generated struct metadata.

## Control Flow
1. For primitive/container types, `TypeOf<T>::type()` returns a static `BasicTypeInfo<T>` instance.
2. For generated structs, the macros emit `deserializeFields()` and `serializeFields()` loops over a compile-time field list.
3. Extended struct macros serialize base fields first, then derived fields.

## Dependencies
- `typeinfo.h`, `types.h`, and `serialization.h`.
- `<type_traits>` transitively through the macros' inheritance checks.

## Integration Points
- Generated protocol code relies on these macros for all request/response/event metadata.
- JSON serializers call into the resulting `TypeInfo` implementations through `Serializer` and `Deserializer`.
- `dap::any` serialization of custom objects depends on the emitted `serialize()` and `deserialize()` overrides.

## Risks
- `DAP_OFFSETOF` uses a nonstandard reinterpret-cast trick to avoid null dereference UB; it is common practice but still macro-heavy and fragile around exotic member layouts.
- Field order is fixed by macro invocation order, so regeneration drift changes serialization shape immediately.
- Macro-based reflection hides a lot of code generation, which can complicate debugging when a field fails to encode or decode.

## Test/Build Signals
- [any_test.cpp](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmcppdap/src/any_test.cpp) and [json_serializer_test.cpp](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmcppdap/src/json_serializer_test.cpp) both define ad hoc structs with these macros and round-trip them.
- [protocol_events.cpp](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmcppdap/src/protocol_events.cpp) is a generated production use of the same macro set.
