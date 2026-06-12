# Research: sources/cmake/Utilities/cmcurl/lib/http_chunks.h

## Purpose
`http_chunks.h` declares the internal interfaces and state types for HTTP chunked transfer decoding and encoding. It is the contract between generic HTTP code and the implementation in `http_chunks.c`.

## Important APIs/Data Structures
- `ChunkyState`: the decoder state machine enum, covering hex parsing, data consumption, trailer handling, completion, and failure.
- `CHUNKcode`: structured parse/result codes such as `CHUNKE_ILLEGAL_HEX`, `CHUNKE_BAD_CHUNK`, and `CHUNKE_PASSTHRU_ERROR`.
- `struct Curl_chunker`: persistent decoder state with `datasize`, current state, last error code, trailer `dynbuf`, hex buffer, and `ignore_body`.
- `Curl_httpchunk_init()`, `Curl_httpchunk_free()`, `Curl_httpchunk_reset()`, `Curl_httpchunk_read()`, `Curl_httpchunk_is_done()`: the public decoder lifecycle.
- `extern const struct Curl_cwtype Curl_httpchunk_unencoder` and `extern const struct Curl_crtype Curl_httpchunk_encoder`: registration points for the reader/writer stack.
- `Curl_httpchunk_add_reader()`: convenience entry point for installing the upload encoder.

## Control Flow
- The API shape reveals a stateful incremental parser: callers initialize a `Curl_chunker`, feed body bytes repeatedly, inspect completion with `Curl_httpchunk_is_done()`, and free the trailer buffer when finished.
- Separate reader and writer type exports show that chunking participates symmetrically in incoming and outgoing streaming pipelines.

## Dependencies
- Requires `curl_setup.h`, `curlx/dynbuf.h`, and a forward declaration of `struct connectdata`.
- Uses internal writer/reader types and `struct Curl_easy` from surrounding HTTP code even though those details are mostly hidden from this header.

## Integration Points
- Response decoding uses the `Curl_chunker` API directly or via `Curl_httpchunk_unencoder`.
- Request-body encoding uses `Curl_httpchunk_encoder` and `Curl_httpchunk_add_reader()`.
- The trailer `dynbuf` field indicates that trailer headers are preserved and emitted into the generic header-delivery path.

## Risks
- The header exposes the full mutable parser struct, so outside code can accidentally couple itself to implementation details such as state enum values or the trailer buffer.
- `CHUNK_MAXNUM_LEN` depends on `SIZEOF_CURL_OFF_T`, so platform word size changes the maximum supported chunk-size field length.

## Test/Build Signals
- All declarations are under `#ifndef CURL_DISABLE_HTTP`.
- The explicit enums give stable observable states for unit or fuzz-style tests around chunk parser transitions.
- Successful builds require consistent reader/writer type definitions from the surrounding internal transport stack.
