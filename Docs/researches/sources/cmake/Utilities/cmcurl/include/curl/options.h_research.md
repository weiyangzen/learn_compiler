# Research: sources/cmake/Utilities/cmcurl/include/curl/options.h

## Purpose
`options.h` exposes reflective metadata for easy-handle options. Instead of hardcoding only the `CURLOPT_*` enum values, callers can enumerate or look up option descriptors at runtime.

## Important APIs/data structures
- Option type classifier: `curl_easytype` with `CURLOT_LONG`, `CURLOT_VALUES`, `CURLOT_OFF_T`, `CURLOT_OBJECT`, `CURLOT_STRING`, `CURLOT_SLIST`, `CURLOT_CBPTR`, `CURLOT_BLOB`, `CURLOT_FUNCTION`.
- Option descriptor: `struct curl_easyoption` with `name`, `id`, `type`, and `flags`.
- Flags: `CURLOT_FLAG_ALIAS`.
- Reflection functions: `curl_easy_option_by_name`, `curl_easy_option_by_id`, `curl_easy_option_next`.

## Control flow
The common pattern is metadata lookup rather than transfer execution. A caller can resolve a name to an option descriptor, map an enum id back to metadata, or iterate the full option table with `curl_easy_option_next`. That enables generic tooling such as inspectors, bindings, or documentation generators built on top of libcurl’s option registry.

## Dependencies
- Relies on `CURLoption` and `CURL_EXTERN` from the core headers.
- No direct includes are present; it is meant to be reached through `curl.h`.

## Integration points
- The `type` field bridges the reflective API to the `CURLoption` numeric ranges from `curl.h`.
- Alias flags help compatibility layers distinguish canonical option names from retained historical names.
- Tooling that builds config UIs or language bindings can use this API to avoid duplicating the option table.

## Risks
- The metadata describes argument categories, but callers still need to marshal actual C values correctly when invoking the variadic `curl_easy_setopt`.
- Aliased names can lead to duplicate presentation or conflicting canonicalization if `CURLOT_FLAG_ALIAS` is ignored.
- Since iteration is table-driven, consumers should not assume ordering stability unless they control the exact vendored libcurl version.

## Test/build signals
- The existence of a dedicated option-reflection API is itself a feature signal beyond bare `CURLOPT_*` constants.
- `curl_easy_option_next` is a straightforward build/runtime probe for whether the option registry is linked correctly.
- The `curl_easytype` enum provides a compact validation target for generated bindings and option schema tests.
