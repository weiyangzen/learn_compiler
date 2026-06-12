# Research: sources/cmake/Utilities/cmcurl/lib/mime.c

## Purpose
`mime.c` implements curl's MIME body builder and streaming engine. It can assemble multipart trees, attach memory/file/callback-backed parts, synthesize MIME headers, encode part data, compute sizes when possible, and expose the result through curl's client-reader upload abstraction.

## Important APIs and Data Structures
- `struct curl_mime` is a multipart container with parent linkage, part list, generated boundary, and readback state.
- `struct curl_mimepart` is the core node type for MIME content. It tracks kind, payload source, headers, names/filenames/types, size, encoder, readback state, and callback hooks.
- `enum mimekind`, `enum mimestate`, and `enum mimestrategy` define source kinds, streaming states, and header-generation policy.
- Public builders include `curl_mime_init()`, `curl_mime_free()`, `curl_mime_addpart()`, `curl_mime_name()`, `curl_mime_filename()`, `curl_mime_data()`, `curl_mime_filedata()`, `curl_mime_type()`, `curl_mime_encoder()`, `curl_mime_headers()`, `curl_mime_data_cb()`, and `curl_mime_subparts()`.
- Internal helpers include `Curl_mime_duppart()`, `Curl_mime_prepare_headers()`, `Curl_mime_add_header()`, `Curl_mime_contenttype()`, `Curl_mime_read()`, and `Curl_creader_set_mime()`.
- `struct mime_encoder` and `struct mime_encoder_state` drive `binary`, `8bit`, `7bit`, `base64`, and `quoted-printable` transfer encodings.

## Control Flow
- MIME trees are built incrementally: create a `curl_mime`, append parts, assign content source and metadata, optionally nest subparts, then prepare headers before upload.
- `cleanup_part_content()` resets a part's content-source state so setters can replace sources safely.
- Reads are state-machine driven. `readback_part()` walks generated headers, end-of-headers, and body states; multipart bodies recurse through `mime_subparts_read()`.
- Content reading splits between raw part reads and encoded reads. Encoders buffer data in `encstate` and emit transformed output while respecting line-length and boundary rules.
- File-backed parts lazily open files on first read; callback-backed parts delegate read/seek/free directly to user callbacks.
- `mime_size()` and `multipart_size()` compute total sizes when possible, combining body size, encoding overhead, and generated headers.
- `Curl_mime_prepare_headers()` synthesizes `Content-Disposition`, `Content-Type`, and `Content-Transfer-Encoding`, and recurses into subparts.
- `Curl_creader_set_mime()` installs a `cr-mime` client reader that rewinds the MIME tree, exposes total length, handles pause/resume/rewind control, and works around tiny-read stalls with an internal buffer.

## Dependencies
- The implementation uses curl helpers from `sendf.h`, `transfer.h`, `curlx/strdup.h`, `curlx/basename.h`, `curlx/strcopy.h`, `curlx/fopen.h`, `curlx/base64.h`, `slist.h`, `curlx/dynbuf.h`, and `rand.h`.
- VMS-specific file-size and fopen behavior is handled inline behind `__VMS`.
- The feature is only active when MIME is enabled and at least one of HTTP, SMTP, or IMAP is enabled.

## Integration Points
- `imap.c` explicitly integrates with this file for `APPEND` uploads by preparing mail headers and installing a MIME reader.
- The client-reader integration means MIME data participates in curl's generic upload pipeline, pause handling, rewind handling, and transfer length reporting.
- Header strategy switches between mail semantics and form semantics, so the same MIME tree machinery can support different protocols.

## Risks
- Streaming logic is deeply stateful and recursive; malformed transitions or excessive nesting are guarded only by `MAX_MIME_LEVELS`.
- Size computation can return unknown (`-1`) for several paths, especially quoted-printable and callback/file sources without reliable size.
- Encoders and tiny-buffer handling are subtle; the explicit workaround in `cr_mime_read()` shows some encoder/read-size combinations can otherwise loop indefinitely.
- Ownership rules for user headers and subparts are configurable, so callers can create leaks or dangling references if they misunderstand `take_ownership`.
- Header synthesis intentionally skips or rewrites some caller-supplied information, which is useful but can surprise integrators.

## Test/Build Signals
- The active implementation is compiled only when MIME is enabled and at least one of HTTP/SMTP/IMAP is enabled; otherwise stub functions return `CURLE_NOT_BUILT_IN`.
- The file contains many explicit feature and platform gates, including `__VMS`.
- The presence of the `cr-mime` reader type and the non-stub builder APIs is the strongest build signal that MIME upload support is live.
