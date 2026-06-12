# Research: sources/ccache/src/ccache/storage/remote/httpstorage.cpp

## Purpose
Implements the builtin HTTP remote storage backend using `cpp-httplib`.

## Important APIs/data structures
Defines `HttpStorageBackend : RemoteStorage::Backend`, helper functions `get_url_path`, `get_partial_url`, `get_url`, and `failure_from_httplib_error`, plus the layout enum `bazel`, `flat`, and `subdirs`. The backend stores the original URL, redacted URL for logs, normalized base path, and `httplib::Client`.

## Control flow
Construction validates that a host exists, configures basic auth from URL user info, enables keep-alive, builds default headers, and parses backend attributes like bearer token, connect timeout, operation timeout, custom headers, and layout. `get()` performs `GET` and returns `nullopt` on non-2xx responses. `put()` may issue a `HEAD` first when overwrite is disabled, then uploads bytes via `PUT`. `remove()` sends `DELETE`. `get_entry_path()` maps the digest into the configured URL layout, including a Bazel-compatible `ac/<sha256-like>` form padded from ccache’s 20-byte digest.

## Dependencies
Depends on ccache version metadata for the User-Agent header, `httplib`, URL parsing, digest formatting, and shared timeout parsing from `RemoteStorage::Backend`.

## Integration points
`storage.cpp` registers this backend when `HAVE_HTTP_STORAGE_BACKEND` is enabled. Attribute parsing here must stay compatible with the config parser’s `@key=value` forwarding and with any documented remote-storage URL format.

## Risks
The backend treats any non-2xx `GET` as missing content, so servers that use other semantics need careful integration. Layout mismatches between client and server-side storage organization can make a valid remote cache look empty. Authentication and custom-header configuration are runtime-only and can fail silently except for logs.

## Test/build signals
Conditional compilation and scheme registration indicate this backend is optional. The explicit mapping from `httplib::Error` to backend failure categories suggests tests likely care about distinguishing timeouts from generic errors.
