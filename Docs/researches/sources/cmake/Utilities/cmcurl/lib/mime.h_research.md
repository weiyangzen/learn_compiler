# Research: sources/cmake/Utilities/cmcurl/lib/mime.h

## Purpose
`mime.h` defines curl's internal MIME object model, streaming states, encoder contracts, and the internal functions exported from `mime.c`.

## Important APIs and Data Structures
- Constants describe boundary sizes, encoder buffer sizes, line-length limits, default content types, and part flags.
- `enum mimekind` distinguishes unset, in-memory, file-backed, callback-backed, and multipart content.
- `enum mimestate` defines the readback state machine for headers, boundaries, body, and termination.
- `enum mimestrategy` distinguishes mail-style and form-style header escaping/generation.
- `struct mime_encoder`, `struct mime_encoder_state`, and `struct mime_state` are the core helper state types used during encoding and streaming.
- `struct curl_mime` and `struct curl_mimepart` are fully declared here, including boundary storage, linkage, callbacks, headers, encoder state, and read status.
- Exported internal helpers include `Curl_mime_initpart()`, `Curl_mime_cleanpart()`, `Curl_mime_duppart()`, `Curl_mime_set_subparts()`, `Curl_mime_prepare_headers()`, `Curl_mime_read()`, `Curl_mime_contenttype()`, `Curl_creader_set_mime()`, and `Curl_mime_add_header()`.

## Control Flow
- The header contains no direct control flow, but it defines the state and callback contracts that `mime.c` executes.
- Disabled-feature branches replace most helpers with macros or constant failure values, which changes behavior at compile time rather than runtime.

## Dependencies
- The header includes `curl_setup.h` and assumes public curl MIME types like `curl_mime`, `curl_mimepart`, callback typedefs, and `struct curl_slist` are available through the broader include graph.

## Integration Points
- Protocol modules such as IMAP can prepare MIME headers and install MIME readers through the functions declared here.
- The explicit exposure of internal structs allows other curl internals to inspect and modify part flags and state directly when needed.
- The stub macros under disabled builds keep callers source-compatible even when MIME support is unavailable.

## Risks
- Full struct exposure gives internal callers flexibility but also makes it easier to couple directly to implementation details.
- Compile-time stubs can hide missing feature support until runtime paths observe `CURLE_NOT_BUILT_IN`.
- The header mixes object-model declarations with feature-gated API availability, so consumers must respect both.

## Test/Build Signals
- The `#if !defined(CURL_DISABLE_MIME) && (!defined(CURL_DISABLE_HTTP) || !defined(CURL_DISABLE_SMTP) || !defined(CURL_DISABLE_IMAP))` gate is the main build signal.
- Stub macros/functions in the disabled branch clearly show what callers should expect when MIME support is absent.
