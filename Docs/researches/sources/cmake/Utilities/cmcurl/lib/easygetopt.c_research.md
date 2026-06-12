# Research: sources/cmake/Utilities/cmcurl/lib/easygetopt.c

## Purpose
Implements runtime introspection over libcurl easy options, allowing callers to look up option metadata by name, numeric id, or iteration order.

## Important APIs/data structures
- `lookup(const char *name, CURLoption id)`: internal linear search over `Curl_easyopts`.
- Public APIs: `curl_easy_option_by_name`, `curl_easy_option_by_id`, `curl_easy_option_next`.
- Uses generated option table `Curl_easyopts[]` from [`easyoptions.c`](sources/cmake/Utilities/cmcurl/lib/easyoptions.c).

## Control flow
- In normal builds, `lookup()` linearly scans until the terminal null-name entry.
- Name lookups use case-insensitive comparison.
- ID lookups ignore alias entries by checking `CURLOT_FLAG_ALIAS`.
- `curl_easy_option_next()` returns the first entry when passed `NULL`, the next entry when not at the sentinel, or `NULL` at the end.
- With `CURL_DISABLE_GETOPTIONS`, all public functions return `NULL`.

## Dependencies
- `easyoptions.h` for the generated option table declaration and debug consistency checker.
- `Curl_easyopts_check()` assertion in debug builds ensures the generated table is in sync.

## Integration points
- Supports tooling or applications that inspect libcurl option metadata at runtime.
- Entirely table-driven off [`easyoptions.c`](sources/cmake/Utilities/cmcurl/lib/easyoptions.c).

## Risks
- Linear lookup is simple but not optimized; acceptable for metadata paths, not hot loops.
- Alias filtering means option ids and names do not map symmetrically.

## Test/build signals
- Debug builds assert table consistency before use.
- `CURL_DISABLE_GETOPTIONS` removes functionality cleanly, which should be covered by feature-matrix builds.
