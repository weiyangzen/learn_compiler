# Research: sources/cmake/Utilities/cmcurl/lib/vauth/digest.h

## Purpose
This header is the small public surface for Digest-specific parsing helpers shared inside libcurl's auth layer. Its role is to publish pair-length limits and the `Curl_auth_digest_get_pair` parser used by both software Digest code and the Windows SSPI Digest path.

## Important APIs and Data Structures
- `DIGEST_MAX_VALUE_LENGTH` and `DIGEST_MAX_CONTENT_LENGTH`: fixed parser buffer limits for directive names and directive values.
- `Curl_auth_digest_get_pair`: extracts one `name=value` pair from a challenge string, handling quoted values and escape sequences, and returns the end pointer for iterative parsing.
- No structs are defined here; the header is intentionally narrow and delegates stateful Digest data to `vauth.h` and implementation files.

## Control Flow
There is no executable control flow in the header. The main behavioral contract is that callers allocate buffers sized according to the macros and can repeatedly call `Curl_auth_digest_get_pair` to walk a Digest challenge string.

## Dependencies
- Includes `curl_setup.h`.
- All declarations are gated behind `#ifndef CURL_DISABLE_DIGEST_AUTH`, so users must compile with Digest auth enabled.

## Integration Points
- `digest.c` implements the declared parser.
- `digest_sspi.c` relies on the same parser and constants to scan `realm` and `stale` directives from HTTP Digest challenges.
- Any future internal Digest backend can reuse this parser contract without depending on the larger Digest implementation.

## Risks
- The fixed-size limits are part of the API contract. Callers that assume larger directive names or payloads must either reject them or add truncation checks before use.
- Because the header only exposes the parser, misuse of `endptr` iteration or buffer sizing errors must be handled by each caller.

## Test and Build Signals
- The header's scope is compile-time only and disappears entirely when `CURL_DISABLE_DIGEST_AUTH` is set.
- Its test signal is indirect: successful parsing behavior must be observed through `digest.c` and `digest_sspi.c` consumers.
- The very small API surface suggests low maintenance cost but also means parser regressions affect multiple backends at once.
