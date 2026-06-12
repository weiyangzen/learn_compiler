# Research: sources/gcc/libcc1/connection.cc

## Purpose
This file implements the low-level byte transport used between the GDB-side library and the GCC plugin. It wraps blocking `read`/`write`/`select` calls into the `cc1_plugin::connection` protocol, including support for reentrant callback handling while a reply is pending.

## Important APIs/Data Structures
- `cc1_plugin::connection::send(char)` and `send(const void *, int)` transmit protocol markers and raw payloads.
- `require(char)` and `get(void *, int)` are the receive-side primitives used by marshalling code.
- `do_wait(bool want_result)` is the core event loop behind `wait_for_result()` and `wait_for_query()`.
- Callback dispatch depends on `argument_wrapper<char *>`, `m_callbacks.find_callback`, and `callback_ftype`.

## Control Flow
1. Higher-level RPC code writes a query or reply using `send`.
2. The waiting side enters `do_wait`, `select`s on the main RPC FD and optional auxiliary FD, and retries on `EINTR`.
3. Auxiliary FD readiness is handled first so compiler stderr text can be drained without deadlocking reentrant waits.
4. Main FD bytes are interpreted as protocol markers: `'R'` means a reply is ready, `'Q'` means the peer issued a callback/query, and anything else fails the connection.
5. For `'Q'`, the method name is unmarshalled, looked up in the callback registry, and invoked; control then returns to the wait loop.

## Dependencies
- Uses POSIX `read`, `write`, and `select`.
- Depends on `marshall.hh` and `rpc.hh` for method-name decoding and callback invocation conventions.
- Relies on the callback container declared in `callbacks.hh` and the `status` enum from `status.hh`.

## Integration Points
- This is the transport layer under `marshall.cc`, `rpc.hh`, `libcc1.cc`, `libcp1.cc`, and the plugin-side `context.hh`.
- `gdbctx.hh` subclasses `connection` to route auxiliary output back through a GDB print callback.
- The handshake and all remote front-end operations ultimately flow through this implementation.

## Risks
- Reads and writes assume full-length transfers in one syscall; a short transfer is treated as failure.
- `select(FD_SETSIZE, ...)` is simple but ties the implementation to classic Unix FD semantics and limits.
- Protocol desynchronization produces generic `FAIL`, so diagnostics are weak when the peer misbehaves.

## Test/Build Signals
- Build signal: compile must succeed against POSIX headers and the generated `cc1plugin-config.h`.
- Runtime signal: every RPC path in libcc1/libcp1 relies on `wait_for_result` and callback reentrancy here.
- Deadlock or truncated I/O bugs during user-expression compilation are likely to surface through this file first.
