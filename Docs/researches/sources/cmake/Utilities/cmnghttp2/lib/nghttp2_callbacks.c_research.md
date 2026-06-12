# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_callbacks.c

## Purpose
This implementation provides the constructor, destructor, and setter functions for `nghttp2_session_callbacks`. It is a thin configuration layer that stores application callback pointers for session I/O, frame events, header events, extension handling, error reporting, and random byte generation.

## Important APIs/Data Structures
- `nghttp2_session_callbacks_new`: allocates a zero-initialized callback table with `calloc`, returning `NGHTTP2_ERR_NOMEM` on allocation failure.
- `nghttp2_session_callbacks_del`: frees the callback table.
- Setter functions such as `nghttp2_session_callbacks_set_send_callback`, `..._set_recv_callback2`, `..._set_on_frame_recv_callback`, `..._set_pack_extension_callback2`, and `..._set_rand_callback` each assign one field in the callbacks struct.
- The underlying data structure is `struct nghttp2_session_callbacks`, declared in `nghttp2_callbacks.h`.

## Control Flow
The flow is intentionally flat. Construction allocates one struct, zero-fills it, and returns success or `NGHTTP2_ERR_NOMEM`. After construction, callers populate selected fields via one setter per callback slot. There is no validation, composition logic, or fallback resolution in this file; session code later interprets null versus non-null fields. Destruction is unconditional `free`.

## Dependencies
- `nghttp2_callbacks.h` for the struct layout and callback typedefs.
- `<stdlib.h>` for `calloc` and `free`.
- Error code constants come from nghttp2 public headers pulled in transitively.

## Integration Points
- Session setup code elsewhere in nghttp2 depends on this file to create and populate the callback table before starting a client or server session.
- The header exposes both deprecated and newer callback forms (`send_callback` vs `send_callback2`, similar pairs for recv, padding, read-length, extension packing, and error reporting), so this file is the persistence point for compatibility across API generations.

## Risks
- There is no argument validation; passing a null `cbs` pointer to any setter would crash.
- Setter-only storage means semantic conflicts between deprecated and newer callback variants are resolved elsewhere, not here.
- Because initialization uses zeroed memory, omission of a callback is silently represented as null. That is expected, but bugs can hide until runtime.

## Test/Build Signals
- The code is straightforward and mostly exercised indirectly by session initialization and callback dispatch tests.
- The explicit `NGHTTP2_ERR_NOMEM` path in `nghttp2_session_callbacks_new` is the only local failure branch worth unit-testing directly.
