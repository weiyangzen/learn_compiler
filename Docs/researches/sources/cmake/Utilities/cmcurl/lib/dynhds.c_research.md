# Research: sources/cmake/Utilities/cmcurl/lib/dynhds.c

## Purpose
Implements a small dynamic header collection abstraction used to accumulate, query, mutate, and print HTTP-style headers while enforcing limits on entry count and aggregate string storage.

## Important APIs/data structures
- `struct dynhds` / `struct dynhds_entry` are declared in [`dynhds.h`](sources/cmake/Utilities/cmcurl/lib/dynhds.h).
- Lifecycle: `Curl_dynhds_init`, `Curl_dynhds_free`, `Curl_dynhds_reset`.
- Queries: `Curl_dynhds_count`, `Curl_dynhds_getn`, `Curl_dynhds_get`, `Curl_dynhds_cget`.
- Mutation: `Curl_dynhds_set_opts`, `Curl_dynhds_add`, `Curl_dynhds_cadd`, `Curl_dynhds_h1_add_line`, `Curl_dynhds_h1_cadd_line`.
- Serialization: `Curl_dynhds_h1_dprint`, `Curl_dynhds_to_nva`.
- Unit-test helpers: `dynhds_contains`, `dynhds_count_name`, `dynhds_remove`, `dynhds_set`, and case-insensitive variants.

## Control flow
- New entries are allocated as single blocks containing the struct plus nul-terminated name and value storage.
- `Curl_dynhds_add()` enforces `max_entries` and `max_strs_size`, grows the entry pointer array in chunks of 16, and appends at the end.
- Optional `DYNHDS_OPT_LOWERCASE` lowercases header names at insertion time.
- HTTP/1 parsing helpers split on the first `:`, trim leading blank space before the value, strip trailing CR/LF, and reject malformed lines without a colon.
- Unit-test removal/mutation helpers compact the array with `memmove` and keep `strs_len` accurate.
- Output helpers either print canonical HTTP/1 lines into a `dynbuf` or expose an `nghttp2_nv` array referencing the stored strings.

## Dependencies
- `strcase.h` for case-insensitive comparisons and lowercasing.
- `curlx/dynbuf.h` and optional `nghttp2/nghttp2.h`.

## Integration points
- Suitable for HTTP header parsing/assembly layers and HTTP/2 translation.
- Because stored strings are stable within each entry allocation, `Curl_dynhds_to_nva()` can hand pointers directly to nghttp2 consumers.

## Risks
- `strs_len` counts name/value bytes but not separators or terminating NULs; limit calculations assume that convention consistently.
- Returned `nghttp2_nv` arrays reference header storage owned by `dynhds`; freeing/resetting the header set invalidates them.
- Lowercasing only affects newly added entries, not existing ones, which can surprise callers toggling options mid-stream.

## Test/build signals
- The file exposes many `UNITTEST` helpers, indicating active direct test coverage.
- Feature-gated `USE_NGHTTP2` serialization path should be validated separately from core header logic.
