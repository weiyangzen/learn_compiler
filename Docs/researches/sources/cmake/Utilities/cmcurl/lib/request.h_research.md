# Research: sources/cmake/Utilities/cmcurl/lib/request.h

## Purpose
`request.h` defines libcurl's per-request state model and the internal API used to manage request send/receive lifecycle independent of connection reuse.

## Important APIs/Data Structures
- Bit macros such as `REQ_IO_SEND`, `REQ_IO_RECV`, and their `CURL_REQ_*` helpers represent low-level request I/O interest.
- `enum expect100` and `enum upgrade101` capture HTTP-specific request substate that still belongs to the generic request object.
- `struct SingleRequest` is the core data structure. It tracks sizes, byte counters, offsets, timing, response metadata, send buffer state, auth strings, cookies, reader/writer stacks, and many request-completion bits.
- Declares lifecycle functions, buffered send functions, query helpers, and upload-abort/stop helpers.

## Control Flow
- The header encodes the intended request lifecycle:
  initialize once, start/reset per request, send headers and body through the buffered API, monitor `want_send`/`want_recv`, mark upload completion, finish or abort, and finally free the request state.

## Dependencies
- Depends on `bufq.h`, `curl_setup.h`, and many internal forward-declared reader/writer types.
- The structure is coupled to HTTP/RTSP semantics through fields like `httpcode`, `httpversion`, `upgr101`, `location`, and `expect100`-related behavior handled elsewhere.

## Integration Points
- Used broadly by protocol handlers and the transfer engine as the per-request state carrier on `Curl_easy`.
- The send buffer fields connect directly to `request.c`, while reader/writer stacks integrate with content encodings and client callbacks.

## Risks
- `struct SingleRequest` is large and high-fanout. Many modules mutate it, so field semantics must stay precise.
- The mixed protocol-agnostic and HTTP-specific fields make the abstraction practical but leaky; maintainers need to know which flags are universally meaningful and which are protocol-family-specific.

## Test/Build Signals
- Strong compile-time signal because many files include and manipulate this structure.
- No header-local tests, but broad integration coverage exists because nearly all transfers depend on this object.
