# Research: sources/gcc/libcc1/rpc.hh

## Purpose
This header implements libcc1’s higher-level RPC framework on top of `connection` and `marshall`. It covers outgoing method calls, incoming callback dispatch, argument lifetime management, and automatic reply marshalling.

## Important APIs/Data Structures
- `argument_wrapper<T>` and specialization `argument_wrapper<T *>`.
- Outgoing call template:
  - `call(connection *conn, const char *method, R *result, Arg... args)`
- Tuple-based recursive decode helper:
  - `unmarshall<I, T...>(connection *, std::tuple<T...> &)`
- Callback adapter template class:
  - `invoker<R, Arg...>`
  - `invoker::invoke<func>(connection *)`

## Control Flow
1. Outgoing callers send `'Q'`, the method name, argument count, and arguments, then wait for a reply and unmarshal the result.
2. Incoming callback processing first verifies the encoded argument count with `unmarshall_check`.
3. Arguments are decoded into `argument_wrapper` objects so pointer payloads can own their temporary allocations safely.
4. `invoker` recursively unwraps the tuple and calls the target function with native arguments.
5. The callback implementation then sends `'R'` and marshals the return value back to the requester.

## Dependencies
- Depends on `status.hh`, `connection.hh`, and `deleter.hh`.
- Relies heavily on overloads declared in `marshall.hh`.
- Uses `<tuple>` facilities indirectly through the standard library included elsewhere by users.

## Integration Points
- Central to all method dispatch between GDB-side libraries and GCC plugins.
- Used by `libcc1.cc`/`libcp1.cc` to generate outward-facing method tables and by `libcc1plugin.cc`/`libcp1plugin.cc` to register inbound handlers.
- Callback names and signatures from `.def` files are realized through these templates.

## Risks
- The protocol carries only argument count plus raw values; type mismatches are detected late and usually only as `FAIL`.
- Return type `R` is assumed marshallable; unsupported types become compile-time template failures.
- Pointer argument lifetime is temporary and local to callback invocation, so callees must not retain raw pointers beyond the call.

## Test/Build Signals
- Strong build signal: nearly every libcc1 RPC surface instantiates this header.
- Runtime signal: query/reply correctness, callback reentrancy, and pointer-argument cleanup all depend on this logic.
- Argument-count mismatches are one of the clearest protocol-integration failure signals exposed here.
