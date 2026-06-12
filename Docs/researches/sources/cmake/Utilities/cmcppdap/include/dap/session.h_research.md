# Research: sources/cmake/Utilities/cmcppdap/include/dap/session.h

## Purpose
This header defines the typed Debug Adapter Protocol session interface. It hides message framing and type erasure behind template helpers so callers can register strongly typed request/event handlers and send typed requests/events.

## Important APIs/Data Structures
- `Error`: lightweight protocol error container with formatted constructors and truthy-on-message semantics.
- `template <typename T> ResponseOrError<T>`: disjoint container used for request results.
- `enum OnInvalidData { kIgnore, kClose }`: policy for malformed incoming payloads.
- `class Session`: abstract transport-independent endpoint with typed `registerHandler()`, `registerSentHandler()`, `send()`, `connect()`, `bind()`, and lower-level erased callback interfaces.
- Internal aliases such as `GenericRequestHandler`, `GenericResponseHandler`, and `GenericEventHandler` define the erased dispatch contract.

## Control Flow
1. A client creates a session through `Session::create()`.
2. Template `registerHandler()` overloads inspect the supplied callable with `traits::ParameterType` and `CompatibleWith`.
3. Each typed handler is wrapped into an erased callback keyed by `TypeOf<T>::type()`.
4. `send(request)` creates a `promise`, forwards erased type info plus payload pointer, and resolves the future from the eventual response callback.
5. `bind()` composes `connect()` with `startProcessingMessages()`, leaving framing and dispatch implementation to the concrete session class.

## Dependencies
- `future.h`, `io.h`, `traits.h`, `typeinfo.h`, `typeof.h`.
- `<functional>` for handler storage.

## Integration Points
- Request and event eligibility comes from protocol structs derived from `dap::Request` and `dap::Event`.
- Reader/writer abstractions from `io.h` provide the underlying transport.
- Serializer/typeinfo layers convert between raw payload text and typed request/event objects before these callbacks run.

## Risks
- Request handlers with asynchronous callbacks must call success or error exactly once; the header documents this but cannot enforce it.
- `send()` reports transport submission failure as a synthetic `Error("Failed to send request")`, which merges transport and protocol failure paths.
- The implementation is heavily template- and trait-driven; subtle signature mismatches fail at compile time with potentially noisy diagnostics.

## Test/Build Signals
- [dap_test.cpp](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmcppdap/src/dap_test.cpp) validates global initialize/terminate behavior that concrete session machinery depends on.
- The listed subset does not include the concrete `Session` implementation, so most assurance here is compile-time template instantiation plus indirect serializer/transport tests.
