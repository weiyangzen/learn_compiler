# Research: sources/cmake/Utilities/cmcurl/lib/http_chunks.c

## Purpose
`http_chunks.c` implements both sides of HTTP/1.1 chunked transfer coding: a decoder for chunked response bodies and an encoder that wraps outgoing request bodies into chunked framing. It also exposes connection reader/writer adapters so chunked encoding can participate in libcurl's streaming pipeline.

## Important APIs/Data Structures
- `struct Curl_chunker`: persistent decoder state holding current chunk size, parser state machine value, error code, trailer accumulator, hex buffer, and `ignore_body` mode.
- Decoder lifecycle functions: `Curl_httpchunk_init()`, `Curl_httpchunk_reset()`, `Curl_httpchunk_free()`, `Curl_httpchunk_is_done()`, `Curl_httpchunk_read()`.
- `httpchunk_readwrite()`: the central decoder state machine shared by direct callers and the writer adapter.
- `struct chunked_writer` plus `Curl_httpchunk_unencoder`: incoming-body writer that dechunks response bytes before forwarding them.
- `struct chunked_reader` plus `Curl_httpchunk_encoder`: outgoing-body reader that reads raw data from the next reader and emits chunk headers/trailers.
- `Curl_httpchunk_add_reader()`: attaches the chunked transfer-encoding reader to a transfer.

## Control Flow
- Decoder initialization sets the state to `CHUNK_HEX` and prepares a trailer buffer.
- `httpchunk_readwrite()` processes bytes in a loop over explicit states:
  - `CHUNK_HEX`: accumulate hex digits for the next chunk size.
  - `CHUNK_LF`: skip through the line ending after the size and optional extension.
  - `CHUNK_DATA`: forward up to `datasize` body bytes to the client/writer chain.
  - `CHUNK_POSTLF`: consume the CRLF after a data chunk.
  - `CHUNK_TRAILER`, `CHUNK_TRAILER_CR`, `CHUNK_TRAILER_POSTCR`: collect and emit trailer headers until the terminating blank line.
  - `CHUNK_STOP` and `CHUNK_DONE`: finalize successfully; `CHUNK_FAILED` is terminal.
- If `http_te_skip` is active, the original chunked bytes are passed through while the state machine still tracks framing for length/completion purposes.
- The writer adapter `cw_chunked_write()` invokes the same decoder, translates chunk parser failures into user-facing error strings, and marks downloads complete when the last chunk is seen.
- The encoder side buffers generated chunk frames in `chunkbuf`. `add_chunk()` reads raw data from the next reader, prefixes `<hex>\r\n`, appends `\r\n`, and when EOS is reached calls `add_last_chunk()`.
- `add_last_chunk()` emits `0\r\n`, optionally invokes the user trailer callback, validates that each trailer has a colon followed by a space, writes accepted trailers, and closes with the final CRLF.

## Dependencies
- Uses `urldata.h`, tracing, client-write/send plumbing, `dynbuf`, reader/writer stack abstractions, and string parsing helpers.
- Depends on libcurl callback state for optional request trailers.

## Integration Points
- Integrated into the receive path via `Curl_httpchunk_unencoder`, which sits in the writer chain and transforms incoming chunked bodies before client delivery.
- Integrated into the send path via `Curl_httpchunk_encoder` and `Curl_httpchunk_add_reader()`, allowing transfer-encoding chunked uploads without requiring callers to pre-buffer the body.
- Trailer handling bridges protocol framing with user callbacks and generic header delivery (`CLIENTWRITE_HEADER | CLIENTWRITE_TRAILER`).

## Risks
- The decoder is tolerant of missing CR in some transitions, which matches existing HTTP robustness patterns but can mask malformed peers.
- Incorrect consumption accounting would corrupt higher-level buffering because callers depend on `pconsumed`.
- Trailer validation for outgoing uploads is intentionally narrow; malformed trailers are skipped, which may surprise callers expecting strict failure.
- EOS handling is sensitive: if the stream ends while the decoder is not complete, the writer returns `CURLE_PARTIAL_FILE`.

## Test/Build Signals
- Built only when HTTP support is enabled.
- The explicit state machine and enumerated `CHUNKcode` values make this module a strong candidate for deterministic parser tests over partial-buffer boundaries and malformed inputs.
- Good runtime signals include correct trailer propagation, pass-through mode under `http_te_skip`, and upload chunk generation with and without a trailer callback.
