# Research: sources/cmake/Utilities/cmcurl/include/curl/typecheck-gcc.h

## Purpose
`typecheck-gcc.h` adds compile-time type checking around libcurl’s variadic APIs for supported GCC/Clang C builds. It rewrites `curl_easy_setopt`, `curl_easy_getinfo`, and `curl_multi_setopt` as macros that validate argument types and emit targeted warnings before forwarding to the real functions.

## Important APIs/data structures
- Wrapper macros: `curl_easy_setopt`, `curl_easy_getinfo`, `curl_multi_setopt`, and the passthrough `curl_share_setopt`.
- Warning generator macro: `CURLWARNING(id, message)`, which creates `__warning__` attributed helper functions.
- Option/info classifiers: `curlcheck_long_option`, `curlcheck_off_t_option`, `curlcheck_string_option`, `curlcheck_cb_data_option`, `curlcheck_slist_option`, `curlcheck_string_info`, `curlcheck_long_info`, `curlcheck_off_t_info`, and related helpers.
- Type predicates: `curlcheck_ptr`, `curlcheck_arr`, `curlcheck_string`, `curlcheck_curl`, `curlcheck_long`, `curlcheck_off_t`, `curlcheck_FILE`, `curlcheck_postfields`, `curlcheck_cb_compatible`.
- Callback compatibility typedef families such as `Wcurl_read_callback*`, `Wcurl_write_callback*`, `Wcurl_ssl_ctx_callback*`, and many others that widen accepted but compatible signatures.

## Control flow
Each wrapper is a GNU statement-expression. If the option or info argument is compile-time constant, the macro runs through a sequence of nested `if` checks to classify the requested API contract and compare the provided expression type against the expected category. On mismatch it calls a synthetic warning function that emits a specific compiler warning string. After checks, it invokes the underlying function pointer form `(curl_easy_setopt)(...)` or equivalent to avoid recursive macro expansion.

## Dependencies
- Depends heavily on GNU/Clang extensions: `__extension__`, `__builtin_constant_p`, `__builtin_types_compatible_p`, `__typeof__`, statement expressions, and warning attributes.
- Uses the callback, enum, and struct declarations from `curl.h`.
- Assumes function prototypes like `fread`/`fwrite` are visible for some callback compatibility paths.

## Integration points
- `curl.h` includes this header only for supported non-C++ GCC/Clang builds when `CURL_DISABLE_TYPECHECK` is not defined.
- The wrapper logic is tightly coupled to the `CURLoption`, `CURLINFO`, and `CURLMoption` spaces from `curl.h` and `multi.h`.
- This file is effectively part of libcurl’s developer ergonomics layer: it does not change runtime behavior, but it meaningfully changes compile diagnostics for API consumers.

## Risks
- The checks are intentionally compiler-specific and disabled in C++, so safety is build-mode dependent.
- The predicates are conservative approximations in places; for example `curlcheck_cb_data` is explicitly “less strict” and `curlcheck_NULL` is noted as not fully accurate because arguments must not be evaluated.
- The option-classification tables must track additions to the public API. If a new option is added in `curl.h` but not here, the typechecker silently loses precision for that symbol.
- The diagnostic text is only as correct as the wrapper tables; there is already a suspicious message string for trailer callbacks (`curl_trailerfunc_ok`) that looks like a naming mismatch rather than a type name.

## Test/build signals
- Presence of this header in the include chain is a strong signal that C consumers on GCC/Clang should receive compile-time diagnostics for common libcurl misuse.
- The explicit warning strings are natural golden outputs for compiler-facing regression tests.
- The many compatibility typedef variants show which callback signature variations libcurl deliberately tolerates in practice.
