# Research: sources/cmake/Utilities/cmcurl/include/curl/easy.h

## Purpose
`easy.h` declares the public “easy interface” lifecycle and data-path functions for a single libcurl transfer handle. It also defines the `curl_blob` carrier used by blob-valued options.

## Important APIs/data structures
- `struct curl_blob` with `data`, `len`, and `flags`.
- Blob ownership flags: `CURL_BLOB_COPY`, `CURL_BLOB_NOCOPY`.
- Easy lifecycle and execution functions: `curl_easy_init`, `curl_easy_setopt`, `curl_easy_perform`, `curl_easy_cleanup`.
- Introspection and duplication: `curl_easy_getinfo`, `curl_easy_duphandle`, `curl_easy_reset`.
- Connected-socket data path: `curl_easy_recv`, `curl_easy_send`.
- Keepalive helper: `curl_easy_upkeep`.

## Control flow
The header defines the standard easy-handle lifecycle. A caller creates a handle with `curl_easy_init`, configures it through variadic `curl_easy_setopt`, performs a transfer with `curl_easy_perform`, optionally queries result state via `curl_easy_getinfo`, and then releases the handle with `curl_easy_cleanup`. Alternative branches include cloning an existing configuration with `curl_easy_duphandle`, restoring defaults while keeping selected caches/live connections with `curl_easy_reset`, or entering a connect-only mode where `curl_easy_recv` and `curl_easy_send` operate on the established socket.

## Dependencies
- Depends on `CURL`, `CURLcode`, `CURLoption`, `CURLINFO`, `size_t`, and `CURL_EXTERN`, all supplied through `curl.h`.
- Does not include headers itself; it relies on inclusion ordering from `curl.h`.

## Integration points
- `curl.h` includes this file last, making it the normal path by which applications see these declarations.
- `curl_easy_setopt` uses the `CURLoption` enum from `curl.h`; `curl_easy_getinfo` uses `CURLINFO`.
- `curl_easy_recv` and `curl_easy_send` integrate with `CURLOPT_CONNECT_ONLY` semantics described in comments and with websocket helpers in `websockets.h`.
- `struct curl_blob` is referenced by blob-valued easy options such as certificate/key blob settings.

## Risks
- `curl_easy_setopt` and `curl_easy_getinfo` are variadic and type-sensitive, which makes misuse likely if `typecheck-gcc.h` is not active.
- The comments constrain timing: `curl_easy_getinfo` results are undefined before transfer completion.
- `curl_easy_recv` and `curl_easy_send` are only valid after a successful connect-only transfer path; using them in the wrong lifecycle phase is an integration hazard.
- `curl_blob.flags` reserves all bits except bit 0, so callers should not invent new ownership semantics.

## Test/build signals
- The header is small and stable, which makes it a good surface for compile tests of handle lifecycle availability.
- Blob support is signaled by the presence of `struct curl_blob` and corresponding option types in `curl.h`.
- Comments provide behavioral test anchors: reset keeps live connections/session caches, and connect-only send/recv require a prior successful `curl_easy_perform`.
