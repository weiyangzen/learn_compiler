# Research: sources/cmake/Utilities/cmcurl/lib/urlapi.c

## Purpose
`urlapi.c` implements libcurl's internal and public URL object API around `CURLU`. It parses absolute and relative URLs into structured parts, normalizes host and path data, supports URL mutation and formatted extraction, and provides comparison helpers such as same-origin checks.

## Important APIs/data structures
- Lifecycle APIs: `curl_url`, `curl_url_cleanup`, and `curl_url_dup`.
- Parsing and validation helpers: `Curl_junkscan`, `Curl_is_absolute_url`, `parse_scheme`, `parse_authority`, `parse_hostname_login`, `parse_port`, `ipv4_normalize`, `ipv6_parse`, `hostname_check`, and `urldecode_host`.
- URL assembly and mutation APIs: `curl_url_set`, `set_url`, `set_url_scheme`, `set_url_port`, `urlset_clear`, and `Curl_url_set_authority`.
- URL formatting APIs: `curl_url_get`, `urlget_url`, and `urlget_format`.
- Relative resolution and normalization helpers: `redirect_url`, `handle_path`, `handle_query`, `handle_fragment`, `dedotdotify`, and `urlencode_str`.
- Policy helper: `Curl_url_same_origin`.
- Primary state is `struct Curl_URL` from `urlapi-int.h`, which stores each URL component and flags such as `query_present`, `fragment_present`, and `guessed_scheme`.

## Control flow
Parsing starts with `curl_url_set(..., CURLUPART_URL, ...)` or the internal `parseurl`. `Curl_junkscan` rejects oversized input or control characters first. `Curl_is_absolute_url` and `parse_scheme` determine whether the input is absolute, relative, or eligible for default or guessed scheme handling. Non-`file:` URLs then flow through `parse_authority`, which extracts embedded login credentials, parses or normalizes the port, classifies the host as name, IPv4, or IPv6, decodes percent-encoding where needed, and validates the hostname.

After authority parsing, `parseurl` splits off fragment and query, stores them through `handle_fragment` and `handle_query`, then passes the remaining path through `handle_path`. When `CURLU_PATH_AS_IS` is not set, `handle_path` invokes `dedotdotify` to apply RFC 3986 dot-segment removal. Successful parses are committed through `parseurl_and_replace`, which swaps the temporary parsed state into the destination `CURLU`.

Mutation via `curl_url_set` is part-specific. It can clear individual parts on `NULL`, enforce scheme and port syntax, encode path/query/fragment pieces, append queries, validate hostnames, or replace the entire URL. Full-URL replacement uses `set_url`, which detects whether the new input is absolute or relative; relative updates call `redirect_url`, which combines the relative reference with the existing absolute URL and reparses the result.

Extraction via `curl_url_get` can return individual parts or a reconstructed URL string. `urlget_format` handles optional URL decode, URL encode, `+` decoding for query strings, and IDN punycode conversions. `urlget_url` rebuilds a canonical URL, optionally injecting default ports, suppressing guessed schemes, preserving blank query or fragment markers, and formatting IPv6 zone identifiers.

## Dependencies
- Internal declarations from `urldata.h`, `urlapi-int.h`, and `url.h`.
- Utility helpers from `escape.h`, `idn.h`, `strcase.h`, `curl_memrchr.h`, `curlx/inet_pton.h`, `curlx/inet_ntop.h`, `curlx/strdup.h`, and `curlx/strparse.h`.
- Scheme metadata from `Curl_get_scheme` and related protocol registration in the wider libcurl core.
- Public URL API definitions from `<curl/urlapi.h>`.

## Integration points
- `url.c` relies on this module to normalize request URLs before building connection state, including default-scheme handling, part extraction, and round-tripped normalized URLs.
- Public libcurl URL API consumers use `curl_url_*` directly, so this file serves both internal transfer setup and external API behavior.
- HTTP/2 server-push code uses `Curl_url_set_authority` to rewrite authority safely without reparsing unrelated URL parts.
- Redirect, origin, and security decisions depend on `redirect_url` and `Curl_url_same_origin` semantics matching browser-like expectations where intended.

## Risks
- URL parsing is security-sensitive and compatibility-sensitive. Small changes in host validation, credential extraction, or relative resolution can alter auth scoping, proxy destinations, or redirect targets.
- The module stores URL parts in a normalized but not uniformly decoded form; callers must request decoding explicitly, and mistakes can cause double-encoding or incorrect comparisons.
- Host parsing intentionally accepts and normalizes legacy numeric IPv4 forms and IPv6 zone identifiers. Changes here risk breaking compatibility or opening parser confusion around ambiguous hosts.
- `curl_url_set` contains many flag-sensitive branches. New flags or changed interactions can regress append-query semantics, guessed-scheme behavior, or blank query and fragment preservation.
- The parser aggressively frees and replaces internal state on some failures. Ownership bugs here would affect both public API users and internal request setup.

## Test/build signals
- The file includes several `UNITTEST`-annotated helper declarations such as `urlencode_str`, `parse_port`, `ipv6_parse`, `ipv4_normalize`, and `dedotdotify`, which signal existing fine-grained parser tests.
- Correctness should be validated across builds with and without IDN and IPv6 support because host handling changes behavior under those feature flags.
- Integration tests that exercise redirect resolution, query appending, authority parsing, default ports, HSTS or origin-sensitive flows, and public `curl_url_*` round-trips are strong signals for regression detection.
