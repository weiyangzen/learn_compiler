# Research: sources/cmake/Utilities/cmcurl/lib/content_encoding.c
## Purpose
Implements libcurl's HTTP content and transfer decoding stack for this vendored `cmcurl` copy. It translates `Content-Encoding` and `Transfer-Encoding` header values into a chain of `Curl_cwriter` decoders and provides runtime support for `deflate`, `gzip`, `br`, `zstd`, `identity`, and `chunked` handling when the build enables them.

## Important APIs/Data Structures
The core API is `Curl_build_unencoding_stack()`, which parses a comma-separated encoding list and instantiates `Curl_cwriter` nodes. `Curl_get_content_encodings()` exposes the advertised encodings string. Important internal structures are `struct zlib_writer`, `struct brotli_writer`, and `struct zstd_writer`, each embedding `struct Curl_cwriter` plus backend-specific decompressor state and a fixed 16 KiB output buffer.

## Control Flow
The file is split by backend feature macros. Each decoder has `init`, `write`, and `close` callbacks, then `find_unencode_writer()` and `Curl_build_unencoding_stack()` choose and chain them in decoding order. The stack builder trims blanks, enforces `MAX_ENCODE_STACK`, special-cases `chunked`, rejects invalid transfer-encoding order, and falls back to a deferred `error_writer` so unknown encodings fail only if body data reaches them.

## Dependencies
It depends on `urldata.h` for `Curl_easy`, `sendf.h` for `Curl_cwriter_*` helpers, `curlx/dynbuf.h` for string construction, and `curl_trc.h` for write tracing. External library dependencies are conditional: zlib via `<cm3p/zlib.h>`, Brotli via `<brotli/decode.h>`, and Zstandard via `<zstd.h>`.

## Integration Points
This code plugs directly into libcurl's HTTP receive pipeline through the `Curl_cwriter` abstraction. It also references `Curl_httpchunk_unencoder` for transfer decoding and honors request flags like `http_transfer_encoding`, `http_te_skip`, and `http_ce_skip`, so higher-level option parsing in `Curl_easy` decides whether decoders are applied, ignored, or treated as protocol violations.

## Risks
Decoder behavior is highly build-dependent, so runtime capabilities differ across configurations. The zlib path contains compatibility workarounds for raw deflate streams and external trailers, which is useful but increases edge-case complexity. The stack intentionally defers unknown encoding failure until data is written; that preserves setup behavior but can postpone errors until after headers are accepted.

## Test/Build Signals
`CURL_DISABLE_HTTP` compiles the file down to `CURLE_NOT_BUILT_IN`/`identity` stubs. `HAVE_LIBZ`, `HAVE_BROTLI`, and `HAVE_ZSTD` gate backend support, and zlib older than 1.2.5.2 is rejected at compile time. The file also encodes protocol constraints in code, including duplicate `chunked` suppression and RFC 9112 ordering checks, which are useful regression targets.
