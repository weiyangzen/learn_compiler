# Research: sources/cmake/Utilities/cmcppdap/include/dap/protocol.h

## Purpose
This generated header is the schema surface for `cmcppdap`'s Debug Adapter Protocol model. It declares the tag bases `Request`, `Response`, and `Event`, then defines the concrete request/response/event payload structs and helper aliases used by typed session, serialization, and transport layers.

## Important APIs/Data Structures
- `struct Request`, `struct Response`, `struct Event`: marker bases used by traits and `Session`.
- Every request struct exposes `using Response = ...` so `Session::send()` can infer the reply type.
- Protocol payloads are expressed with `dap::optional`, `dap::variant`, `dap::array`, `dap::object`, and scalar wrappers from `types.h`.
- `DAP_DECLARE_STRUCT_TYPEINFO(...)` appears for each protocol type, declaring the reflection hooks later consumed by serializers.

## Control Flow
There is no runtime logic in this header. The operational flow is declarative:
1. A caller constructs a request/event struct from these definitions.
2. `TypeOf<T>` metadata, declared here and implemented elsewhere, drives field-wise serialization.
3. `Session` uses the request's `Response` alias and the base-class hierarchy to route typed messages.

## Dependencies
- Local dependencies: `optional.h`, `typeinfo.h`, `typeof.h`, `variant.h`.
- STL dependencies: `string`, `vector`, `type_traits`.

## Integration Points
- `session.h` treats any derived `Request`/`Event` as sendable and registerable.
- JSON serializers use the declared typeinfo hooks to encode/decode these structs.
- Generated implementation files such as [protocol_events.cpp](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmcppdap/src/protocol_events.cpp) provide concrete field metadata for some declared types.

## Risks
- The file is generated for DAP version `1.65.0`; schema drift requires regeneration, not manual edits.
- Many payloads use deeply nested `optional<variant<...>>`, which increases runtime type ambiguity and weakens compile-time guarantees at integration boundaries.
- Recursive types such as `Source` can amplify serialization bugs or stack-heavy traversal if downstream serializers are careless.
- Because this header is only declarations plus comments, missing generated `TypeInfo` implementations fail late at link or runtime integration stages.

## Test/Build Signals
- Build signal is primarily compilation of all type declarations and `DAP_DECLARE_STRUCT_TYPEINFO` references.
- Event-specific metadata is instantiated in [protocol_events.cpp](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmcppdap/src/protocol_events.cpp).
- The listed tests do not exhaustively validate protocol structs; coverage here is indirect through serializer/session compilation and any higher-level protocol tests outside this subset.
