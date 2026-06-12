# Research: sources/gcc/libcc1/connection.hh

## Purpose
This header declares the `cc1_plugin::connection` abstraction shared by both ends of the libcc1 RPC channel. It centralizes transport primitives, wait-loop entrypoints, callback registration, and optional auxiliary-output forwarding.

## Important APIs/Data Structures
- Class `cc1_plugin::connection` with constructors for main FD only or main FD plus auxiliary FD.
- Public transport API: `send`, `require`, `get`.
- Wait API: `wait_for_result()` for the caller side and `wait_for_query()` for the callee side.
- Callback API: `add_callback(const char *name, callback_ftype *func)`.
- Internal state: `m_fd`, `m_aux_fd`, and `callbacks m_callbacks`.

## Control Flow
1. A user constructs a connection with one or two file descriptors.
2. RPC helpers call `send`/`require`/`get` to serialize and deserialize protocol objects.
3. Query senders call `wait_for_result`; query receivers call `wait_for_query`.
4. Incoming named queries are dispatched to functions previously installed through `add_callback`.
5. Subclasses may override `print` to consume text drained from the auxiliary FD.

## Dependencies
- Includes `status.hh` for the boolean-like status contract.
- Includes `callbacks.hh` for the callback registry type and function signature.
- Implementation is provided in `connection.cc`.

## Integration Points
- `plugin_context` in `context.hh` derives from this type on the plugin side.
- `base_gdb_plugin::local_connection` in `gdbctx.hh` derives from it on the GDB side.
- All RPC and marshalling templates are parameterized in terms of `connection *`.

## Risks
- The class intentionally exposes only minimal error detail, so callers can tell failure occurred but not why.
- It is non-copyable and FD-owning behavior is external, so lifetime mistakes in higher layers can still invalidate the transport.
- Callback name matching is string-based, which makes interface drift between peers a runtime failure.

## Test/Build Signals
- Header-level build signal: many libcc1 units include this directly or indirectly, so signature drift causes broad compile failures.
- Runtime signal: successful callback registration and query waiting in both C and C++ front-end bridges depend on this contract.
- Auxiliary output forwarding is only exercised when GCC child stderr/stdout are wired into the second FD.
