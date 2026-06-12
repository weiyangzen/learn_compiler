# Research: sources/cmake/Utilities/cmcurl/lib/file.c

## Purpose
Implements the `file://` protocol handler for local filesystem reads, uploads, and directory listings. Because file descriptors are not universally pollable like sockets, this handler performs the actual transfer work inside protocol callbacks instead of the standard socket-driven loop.

## Important APIs/data structures
- `struct FILEPROTO`: per-easy-handle state storing decoded path strings and an open fd.
- Metadata key `CURL_META_FILE_EASY`.
- Lifecycle helpers: `file_setup_connection`, `file_done`, `file_disconnect`, `file_cleanup`, `file_easy_dtor`.
- Transfer helpers: `file_connect`, `file_upload`, `file_do`.
- Exported protocol registration: `Curl_protocol_file`.

## Control flow
- `file_setup_connection()` allocates `FILEPROTO` and stores it in the easy handle’s metadata hash.
- `file_connect()` URL-decodes the path with `REJECT_ZERO`, normalizes platform-specific path forms, opens the local file for reading when needed, and caches both the fd and allocated path buffer in `FILEPROTO`.
- `file_do()` is the main do-phase and always sets `*done = TRUE`.
- For uploads, it calls `file_upload()`, which opens the target path for writing/appending, handles resume offsets, borrows the multi upload buffer, reads from the client callback with `Curl_client_read()`, skips bytes before the resume point if required, writes to the target fd, and updates progress.
- For downloads, it `fstat`s the fd, emits synthetic headers such as `Content-Length`, `Accept-ranges`, and `Last-Modified`, enforces time conditions and byte ranges, seeks when resuming, then either reads file contents into the borrowed transfer buffer and forwards them via `Curl_client_write()` or lists directory entries line-by-line when the path is a directory.
- Cleanup frees decoded path storage and closes any open fd.

## Dependencies
- URL decoding from [`escape.c`](sources/cmake/Utilities/cmcurl/lib/escape.c).
- Progress, transfer, range, and client I/O helpers from `progress.h`, `transfer.h`, `curl_range.h`, `sendf.h`, `multiif.h`.
- Filesystem abstractions from `curlx/fopen.h`, `curlx_open`, `curlx_close`, `curlx_fstat`.
- Parsed weekday/month name tables from `parsedate.h` for synthetic `Last-Modified` headers.

## Integration points
- Registered as `Curl_protocol_file` for URL dispatch.
- Uses easy-handle metadata APIs from [`easy.c`](sources/cmake/Utilities/cmcurl/lib/easy.c).
- Integrates with common progress, range, and client-writer infrastructure, so `file://` transfers still surface like network transfers to application callbacks.

## Risks
- Platform path handling is subtle, especially DOS/Windows drive-letter normalization and Amiga absolute-path rules.
- Directory listing support depends on `opendir()`; unsupported platforms hard-fail directory reads.
- Because this protocol bypasses the normal socket-driven transfer loop, pause behavior and some transport expectations differ from network protocols.
- Synthetic response headers are only emitted when `fstat` succeeds; otherwise metadata such as size and mtime are unavailable.

## Test/build signals
- Entire file is gated by `CURL_DISABLE_FILE`.
- Good regression targets include path decoding/rejection, resume handling, range truncation, upload append/truncate behavior, directory listing output, and platform-specific path normalization.
