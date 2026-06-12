# Research: sources/cmake/Utilities/cmcurl/lib/http_aws_sigv4.c

## Purpose
`http_aws_sigv4.c` generates AWS Signature Version 4 style authorization headers for HTTP requests. It canonicalizes request components, computes payload and request hashes, derives the credential scope and signing key, and appends the resulting `Authorization` plus related date/hash headers into libcurl's request state.

## Important APIs/Data Structures
- `struct pair`: lightweight key/value holder used while canonicalizing query parameters.
- `Curl_output_aws_sigv4()`: the public entry point. It drives provider/region/service parsing, canonical request construction, signing, and header emission.
- Helper families visible in the inspected slices:
  - header/date discovery and cleanup: `find_date_hdr()`, `trim_headers()`, `merge_duplicate_headers()`
  - hashing/encoding: `sha256_to_hex()`, payload-hash helpers, query normalization
  - canonical query handling: `canon_query()` and `compare_func()` for sort order
  - memory cleanup helpers for arrays of `pair` and `dynbuf`
- Uses multiple `dynbuf` instances to hold canonical headers, canonical query, signed header names, and canonical path.

## Control Flow
- `Curl_output_aws_sigv4()` starts by rejecting unsupported conditions such as `path_as_is` and short-circuiting when the user already supplied `Authorization`.
- It initializes dynamic buffers early so all failure exits can share cleanup.
- Signature parameters are parsed from `data->set.str[STRING_AWS_SIGV4]`, defaulting to `"aws:amz"`. The accepted format is `provider0[:provider1[:region[:service]]]`.
- Missing `service` and `region` are inferred from the request hostname when possible, with hard failures if the hostname does not have the expected dot-separated shape.
- The code obtains the HTTP method via `Curl_http_method()`, then checks whether a content SHA header is already present. If not, it computes one, with special handling for AWS S3 and its accepted unsigned/special payload forms.
- Timestamp generation uses `time()` and `curlx_gmtime()`, with a debug override through `CURL_FORCETIME`.
- Canonical headers, signed header names, canonical path, and canonical query are then built. Query canonicalization normalizes key/value components, sorts them, and rebuilds the query string.
- Finally the file derives the credential scope, creates the string-to-sign, computes hierarchical HMAC-derived signing material, and emits the final auth/date/hash headers into the request's header storage.

## Dependencies
- Relies on internal request state from `urldata.h`.
- Uses `curl_sha256.h`, escaping utilities, `transfer.h`, string parsing, tracing, and linked-list header storage (`slist.h`).
- Depends on standard time facilities and a large number of internal helper routines in this file for canonicalization.

## Integration Points
- Invoked during request preparation when SigV4 auth is selected.
- Reads existing request headers via libcurl header-check helpers to avoid duplicating `Authorization` or reusing caller-supplied SHA/date material incorrectly.
- Uses the current connection hostname and request method/path/query, so it is tightly coupled to URL parsing and HTTP request assembly upstream.

## Risks
- Canonicalization bugs are high impact: minor differences in header trimming, query ordering, or payload hashing invalidate signatures.
- Service/region inference from hostname is convenient but brittle for nonstandard endpoints.
- This file is large and string-heavy, with many temporary allocations and cleanup paths; memory-leak or partial-cleanup regressions are a realistic maintenance risk.
- The signer rejects `path_as_is`, so callers relying on raw path preservation cannot combine that with SigV4.

## Test/Build Signals
- Built only when HTTP support is available.
- `canon_query()` is explicitly marked `UNITTEST`, which is a strong signal that query canonicalization is expected to be validated independently.
- Useful validation signals include stable signatures under forced timestamps, correct handling of S3 payload hash rules, duplicate-header merging, and no-op behavior when an `Authorization` header already exists.
