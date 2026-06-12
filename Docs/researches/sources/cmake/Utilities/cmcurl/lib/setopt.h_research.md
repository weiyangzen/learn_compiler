# Research: sources/cmake/Utilities/cmcurl/lib/setopt.h

## Purpose
This header is the narrow internal interface for the setopt subsystem. It exposes the reusable string/blob setters, the variadic option dispatcher, and the SSL-version setter helper.

## Important APIs/data structures
- `Curl_setopt_SSLVERSION(struct Curl_easy *data, CURLoption option, long arg)` when `USE_SSL` is enabled, otherwise a macro returning `CURLE_NOT_BUILT_IN`.
- `Curl_setstropt(char **charp, const char *s)`: replace-and-duplicate string storage.
- `Curl_setblobopt(struct curl_blob **blobp, const struct curl_blob *blob)`: replace blob storage with copy-or-reference semantics.
- `Curl_vsetopt(struct Curl_easy *data, CURLoption option, va_list param)`: internal typed option dispatcher.

## Control flow
The header itself contains no runtime logic beyond the SSL-disabled macro fallback. It mainly establishes which helper functions other internal code may call, and under what compile-time conditions.

## Dependencies
- `struct Curl_easy`
- `CURLoption`, `CURLcode`
- `struct curl_blob`
- `va_list`
- `USE_SSL` feature gating

## Integration points
- `setopt.c` implements every declaration here.
- Other internal code can reuse `Curl_setstropt()` and `Curl_setblobopt()` for consistent ownership semantics.
- External-internal boundary note: `Curl_vsetopt()` is intentionally non-static because non-core OS/400 code calls it.

## Risks
- The header is small, but it defines important ownership helpers; declaration drift would break a broad part of the option system.
- The `Curl_setopt_SSLVERSION` macro fallback means callers must be ready for build-time feature removal rather than assuming the symbol exists.

## Test/build signals
- `USE_SSL` toggles a real function declaration versus a constant-error macro.
- Build validation should ensure all users include the correct declaration signature, especially for `va_list`-based `Curl_vsetopt()`.
