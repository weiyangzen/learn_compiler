# Research: sources/cmake/Utilities/cmcppdap/include/dap/typeinfo.h

## Purpose
This header defines `TypeInfo`, the runtime reflection contract for DAP value types. It is the bridge between statically typed C++ structs and erased serialization/session infrastructure.

## Important APIs/Data Structures
- `struct TypeInfo`: virtual interface for naming, size/alignment, placement construction, copy construction, destruction, serialization, and deserialization.
- `TypeInfo::create<T>(ARGS...)`: allocator/registrar helper used by `TypeOf<>` specializations to build persistent metadata objects.
- `deleteOnExit(TypeInfo*)`: private lifecycle hook that centralizes cleanup on library termination.

## Control Flow
1. A `TypeOf<T>::type()` specialization calls `TypeInfo::create()` the first time metadata is needed.
2. The created metadata object is registered for library-exit cleanup.
3. Callers use the returned `TypeInfo` pointer to construct erased storage or serialize/deserialize unknown values.

## Dependencies
- `<functional>`
- `<string>`
- Forward declarations of `any`, `Deserializer`, and `Serializer`.

## Integration Points
- `typeof.h` provides most concrete `TypeInfo` implementations using this interface.
- `serialization.h` and `session.h` rely on `TypeInfo` pointers for erased dispatch.
- `any` stores a `TypeInfo*` alongside data so custom values can survive type erasure.

## Risks
- Lifetime management is global and implicit; incorrect initialize/terminate discipline can leak or prematurely destroy metadata.
- The interface assumes every type can be placement-constructed/copied/destructed through metadata, so non-standard object lifetimes would be hard to integrate safely.

## Test/Build Signals
- No direct unit test exists in the listed files.
- Indirect signals come from `any`, serializer, and session templates, all of which depend on accurate size/alignment and serialization callbacks.
