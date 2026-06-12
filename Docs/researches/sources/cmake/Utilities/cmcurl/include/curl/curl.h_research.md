# Research: sources/cmake/Utilities/cmcurl/include/curl/curl.h

## Purpose
`curl.h` is the primary public libcurl API contract in this vendored `cmcurl` copy. It establishes core opaque handle types (`CURL`, `CURLSH`), platform linkage and socket typedefs, the global error and option namespaces, callback signatures, runtime feature/version queries, MIME/form helpers, share APIs, and inclusion of the higher-level companion headers at the end of the file.

## Important APIs/data structures
- Opaque handles and linkage: `CURL`, `CURLSH`, `CURL_EXTERN`, `curl_socket_t`, `CURL_SOCKET_BAD`.
- Transfer callbacks and support structs: `curl_write_callback`, `curl_read_callback`, `curl_xferinfo_callback`, `curl_progress_callback`, `curl_debug_callback`, `curl_seek_callback`, `curl_sockopt_callback`, `curl_opensocket_callback`, `curl_closesocket_callback`, `curl_trailer_callback`, `curl_prereq_callback`.
- Payload and metadata structures: `struct curl_httppost`, `struct curl_fileinfo`, `struct curl_sockaddr`, `struct curl_slist`, `struct curl_certinfo`, `struct curl_tlssessioninfo`, `struct curl_hstsentry`, `struct curl_index`, `struct curl_khkey`, `struct curl_version_info_data`.
- Error and configuration domains: `CURLcode`, `CURLoption`, `CURLINFO`, `CURLSHcode`, `CURLSHoption`, `curl_sslbackend`, `CURLsslset`, `CURLversion`, `curl_proxytype`, `curl_usessl`, `curl_ftpccc`, `curl_ftpauth`, `curl_ftpmethod`.
- Global/runtime functions: `curl_global_init`, `curl_global_init_mem`, `curl_global_cleanup`, `curl_global_trace`, `curl_global_sslset`, `curl_version`, `curl_version_info`, `curl_easy_strerror`, `curl_share_strerror`, `curl_getdate`, `curl_free`.
- MIME/form helpers: `curl_mime_init`, `curl_mime_addpart`, `curl_mime_*` mutators, deprecated `curl_formadd`, `curl_formget`, `curl_formfree`.
- Share helpers: `curl_share_init`, `curl_share_setopt`, `curl_share_cleanup`.
- SSL session portability: `curl_easy_ssls_import`, `curl_easy_ssls_export`.

## Control flow
This header is declarative, but it encodes the intended lifecycle of libcurl usage. Callers initialize process-global state with `curl_global_init*`, create or configure easy handles through declarations pulled in from `easy.h`, set behavior with `curl_easy_setopt` using the `CURLoption` enum defined here, run transfers, then query results with `curl_easy_getinfo` using the `CURLINFO` namespace. Optional flows branch into MIME posting, sharing state across handles with `CURLSH`, choosing SSL backends before global init, or using exported session material. The tail includes `easy.h`, `multi.h`, `urlapi.h`, `options.h`, `header.h`, `websockets.h`, `mprintf.h`, and optionally `typecheck-gcc.h`, so including `curl.h` becomes the umbrella entry point for the rest of the public API.

## Dependencies
- Directly includes local headers `curlver.h` and `system.h`.
- Pulls in standard/system headers such as `stdio.h`, `limits.h`, `sys/types.h`, `time.h`, and platform socket/select headers.
- Depends on types from later-included sibling headers: `CURLU` from `urlapi.h`, easy/multi/header/websocket APIs, and GCC typecheck wrappers.
- Build behavior varies with macros like `CURL_STATICLIB`, `BUILDING_LIBCURL`, `CURL_HIDDEN_SYMBOLS`, `CURL_NO_OLDIES`, `CURL_DISABLE_TYPECHECK`, and compiler feature probes.

## Integration points
- Everything that configures transfers routes through the `CURLoption` namespace defined here, even when the concrete functions live in `easy.h`.
- `CURLINFO` drives post-transfer inspection through `curl_easy_getinfo`.
- Multi-handle and URL APIs depend on this header’s shared typedefs and enums, which is why `multi.h` and `urlapi.h` include or are included by it.
- Consumers integrating TLS, proxying, HSTS, MIME uploads, SSH host key validation, or DoH all depend on the enums and callback signatures declared here.
- The conditional inclusion of `typecheck-gcc.h` means C builds on supported GCC/Clang versions get compile-time argument validation layered over the variadic APIs.

## Risks
- The `CURLoption` and `CURLINFO` spaces are large and variadic; using the wrong argument type is an easy integration bug without the typecheck layer.
- Many names remain for backward compatibility (`CURLOPT_*` aliases, deprecated enums, deprecated form APIs), which raises the risk of new code binding to obsolete entry points.
- Platform and ABI behavior depends on compile-time macros for symbol visibility and socket types, so mismatched build flags can produce subtle linkage or calling-convention issues.
- Several comments explicitly describe caller obligations: global init ordering, freeing with `curl_free`, and using specific pointer/size types for callbacks and info access.

## Test/build signals
- The header advertises strong compile-time signals: deprecation attributes via `CURL_DEPRECATED`, conditional typechecking via `typecheck-gcc.h`, and platform-dependent symbol decoration via `CURL_EXTERN`.
- Version/build capability can be inspected at runtime with `curl_version_info_data.features` and the `CURL_VERSION_*` bitmask set.
- Feature exposure is encoded in the option and info enums themselves: HTTP/3, HSTS, WebSockets, DoH, ECH, alt-svc, and modern TLS knobs are present in this vendored snapshot.
