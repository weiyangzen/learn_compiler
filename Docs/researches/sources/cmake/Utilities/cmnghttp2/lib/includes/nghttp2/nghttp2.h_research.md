# Research: sources/cmake/Utilities/cmnghttp2/lib/includes/nghttp2/nghttp2.h

## Purpose

`nghttp2.h` is the primary public C API for the bundled nghttp2 library. It establishes ABI/export macros, protocol/version constants, core opaque types, error codes, callback types, session lifecycle entry points, frame submission functions, ALPN helpers, and utility queries. In practice, this header is the contract external callers compile against when embedding HTTP/2 support through nghttp2.

## Important APIs/Data Structures

- `NGHTTP2_EXTERN` controls symbol visibility across static builds, Windows DLL builds, and non-Windows shared-library builds.
- Protocol/version constants define the wire-facing identity for HTTP/2: `NGHTTP2_PROTO_VERSION_ID`, `NGHTTP2_PROTO_ALPN`, `NGHTTP2_CLEARTEXT_PROTO_VERSION_ID`, `NGHTTP2_CLIENT_MAGIC`, and related lengths.
- `nghttp2_session` and `nghttp2_session_callbacks` are opaque public handles for the session engine and its callback table.
- `nghttp2_info` is the public runtime version descriptor returned by `nghttp2_version()`.
- `nghttp2_error` enumerates library return codes, separating recoverable protocol/state issues from fatal allocator/callback/session failures.
- Session construction and teardown APIs include `nghttp2_session_client_new*`, `nghttp2_session_server_new*`, and `nghttp2_session_del()`.
- I/O entry points include `nghttp2_session_send()`, `nghttp2_session_mem_send2()`, `nghttp2_session_recv()`, and `nghttp2_session_mem_recv2()`.
- Request/response/frame submission APIs include `nghttp2_submit_request2()`, `nghttp2_submit_response2()`, `nghttp2_submit_headers()`, `nghttp2_submit_data2()`, `nghttp2_submit_settings()`, `nghttp2_submit_goaway()`, and related helpers.
- ALPN helper declarations `nghttp2_select_next_protocol()` and `nghttp2_select_alpn()` expose the server-side protocol negotiation logic implemented elsewhere.

## Control Flow

- The header defines a callback-driven control model. Applications allocate a callback table, register transport/frame/header callbacks, then create a client or server session with those callbacks.
- Once a session exists, the main event loop alternates between `*_recv*` functions that parse inbound bytes and `*_send*` functions that serialize queued outbound frames.
- Submission APIs enqueue protocol actions rather than writing directly to the network. Actual emission happens later through the send path.
- Flow-control and stream-state query functions let the embedding application decide when it can open streams, resume deferred data, or adjust windows.
- ALPN negotiation is modeled as a pre-session handshake step: callers use `nghttp2_select_alpn()` or the deprecated `nghttp2_select_next_protocol()` before driving the session layer.

## Dependencies

- Direct standard-library dependencies are `stdlib.h`, integer/type headers, `sys/types.h`, `stdarg.h`, and `stddef.h`.
- The header depends directly on `nghttp2ver.h` for `NGHTTP2_VERSION` and `NGHTTP2_VERSION_NUM`.
- Many declarations reference opaque or public types whose implementations live outside this file, such as frames, name/value pairs, priority specs, vectors, rcbufs, and memory allocators.
- The transport and allocator model is callback-based rather than tied to a specific socket or TLS library.

## Integration Points

- External code integrates by including `<nghttp2/nghttp2.h>` and linking against the bundled nghttp2 library.
- TLS stacks integrate through the exported ALPN helper declarations and the `NGHTTP2_PROTO_ALPN` wire-format constant.
- Event-loop or networking code integrates through send/recv callbacks and the `*_mem_send*` / `*_mem_recv*` alternatives for buffer-based I/O.
- Higher-level HTTP stacks integrate through the request/response submission functions, stream user-data accessors, and frame/header callbacks.
- Build systems integrate through `NGHTTP2_STATICLIB`, `BUILDING_NGHTTP2`, and platform visibility rules defined at the top of the header.

## Risks

- This header is very broad, so ABI compatibility is sensitive to any signature, enum, or macro change.
- The mix of deprecated and current APIs increases the chance that downstream code compiles against older entry points such as `nghttp2_select_next_protocol()` or `nghttp2_session_mem_send()`.
- Several behaviors are callback-contract driven; misuse can produce fatal errors, deferred I/O stalls, or incorrect stream lifecycle handling.
- Export macro logic is platform-specific. Misconfigured `BUILDING_NGHTTP2` or `NGHTTP2_STATICLIB` values can cause missing or duplicate symbol visibility at link time.
- The header exposes many protocol-state preconditions through documentation rather than type safety, so callers can easily hit `NGHTTP2_ERR_INVALID_ARGUMENT`, `NGHTTP2_ERR_INVALID_STREAM_STATE`, or related runtime errors.

## Test/Build Signals

- The file contains explicit Windows/MSVC compatibility handling and shared-library visibility annotations, which signals that it is intended as a stable cross-platform public header.
- `NGHTTP2_VERSION_AGE` and the `nghttp2_info` layout show an ABI-conscious versioning strategy.
- The presence of deprecated annotations in comments indicates active compatibility maintenance rather than a frozen API surface.
- No tests or compilation were run for this task; the report is based strictly on declarations and in-header documentation from this file plus its direct include of `nghttp2ver.h`.
