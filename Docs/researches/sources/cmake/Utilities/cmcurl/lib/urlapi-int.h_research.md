# Research: sources/cmake/Utilities/cmcurl/lib/urlapi-int.h

## Purpose
`urlapi-int.h` is the private companion header for libcurl's URL API implementation. It exposes the internal `CURLU` representation and a small set of helper functions and constants that bridge public URL parsing with the wider transfer setup code.

## Important APIs/data structures
- `struct Curl_URL` is the internal storage behind `CURLU`. It keeps URL parts as allocated strings: `scheme`, `user`, `password`, `options`, `host`, `zoneid`, `port`, `path`, `query`, and `fragment`, plus `portnum` and presence flags for blank query or fragment and guessed scheme state.
- Host classification constants `HOST_NAME`, `HOST_IPV4`, `HOST_IPV6`, and `HOST_ERROR` support parsing and normalization paths in `urlapi.c`.
- Query-state constants `QUERY_NO`, `QUERY_NOT_YET`, and `QUERY_YES` control context-sensitive encoding rules.
- `Curl_is_absolute_url` identifies absolute URLs and optionally extracts a scheme.
- `Curl_url_set_authority` replaces only the authority portion of a `CURLU`, used by internal HTTP/2 server-push paths.
- `Curl_junkscan` validates overall URL input for size and disallowed control characters.
- `Curl_url_same_origin` compares base and target origins with default-port awareness.
- `U_CURLU_URLDECODE` and `U_CURLU_PATH_AS_IS` are internal flag aliases to the public `CURLU_*` values.

## Control flow
This header participates in control flow indirectly by defining the shape of the parser state object and the helpers used by both `urlapi.c` and transfer setup code in `url.c`. `url.c` calls `Curl_is_absolute_url`, `Curl_junkscan`, and the public `curl_url_*` entry points to normalize a request URL before copying parts into connection state. `urlapi.c` uses the constants and `struct Curl_URL` layout to steer parsing, encoding, and comparison logic.

## Dependencies
- Includes `curl_setup.h` and the public `<curl/urlapi.h>` declarations.
- Depends on public URL API enums like `CURLUPart`, flags like `CURLU_URLDECODE`, and error type `CURLUcode`.
- Implementations live in `urlapi.c`, while consumers include internal code such as `url.c`.

## Integration points
- Bridges public `CURLU` usage and internal libcurl URL handling by exposing the concrete `struct Curl_URL`.
- Supplies helper declarations used when request setup needs URL introspection without duplicating parser logic.
- `Curl_url_same_origin` is an internal policy hook for redirect or push logic that needs origin checks rather than full string equality.

## Risks
- The comment states that stored strings are URL-encoded; code outside `urlapi.c` must respect that invariant or risk double-decoding or malformed round-trips.
- Because `struct Curl_URL` is private but shared across multiple internal users, field changes can silently break ownership, comparison, or formatting logic.
- The flag aliases create a coupling between internal code and public flag values; changes in the public API must remain consistent here.

## Test/build signals
- Build correctness depends on `urlapi.c` and any internal consumers agreeing on `struct Curl_URL` layout and flag meanings.
- Parser and URL round-trip tests that exercise `curl_url_*`, authority replacement, and origin matching are the practical runtime signals for this header's correctness.
- The small surface area means most failures show up as compile errors or parser behavior regressions rather than isolated unit failures in the header itself.
