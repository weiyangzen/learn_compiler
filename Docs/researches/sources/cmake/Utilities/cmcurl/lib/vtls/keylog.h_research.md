# Research: sources/cmake/Utilities/cmcurl/lib/vtls/keylog.h

## Purpose
This header defines the public interface and size limits for curl's shared TLS key logging facility. It allows individual TLS backends to open the key log file, detect whether logging is enabled, and emit secrets in a common format.

## Important APIs/Data Structures
- Constants:
  - `KEYLOG_LABEL_MAXLEN`: maximum supported secret label length, sized to `CLIENT_HANDSHAKE_TRAFFIC_SECRET`.
  - `CLIENT_RANDOM_SIZE`: fixed 32-byte TLS client random length.
  - `SECRET_MAXLEN`: maximum supported secret length, covering TLS 1.2 master secrets and TLS 1.3 SHA-384 traffic secrets.
- Lifecycle functions:
  - `Curl_tls_keylog_open()`
  - `Curl_tls_keylog_close()`
  - `Curl_tls_keylog_enabled()`
  - `Curl_tls_keylog_file_name()`
- Write functions:
  - `Curl_tls_keylog_write(...)`
  - `Curl_tls_keylog_write_line(const char *line)`

There are no public structs; the API is intentionally function-based.

## Control Flow
The header suggests a simple backend workflow:
1. Call `Curl_tls_keylog_open()` once during backend/session setup if key logging might be used.
2. Query `Curl_tls_keylog_enabled()` before installing expensive or optional exporter callbacks.
3. Emit either structured secrets with `Curl_tls_keylog_write()` or already-formatted lines with `Curl_tls_keylog_write_line()`.
4. Close the file during cleanup with `Curl_tls_keylog_close()`.

The macros also influence control flow in callers by defining the maximum secret sizes they should attempt to pass.

## Dependencies
- Includes `curl_setup.h` for `bool`, `size_t`, and standard type support.
- No backend-specific compile guard is present in the header, which lets all callers include it while relying on the implementation to degrade gracefully when unsupported.

## Integration Points
- GnuTLS and any other supported TLS backend use this header to integrate `SSLKEYLOGFILE` support without owning file I/O themselves.
- The size macros provide a shared contract between backend secret exporters and the common writer implementation.

## Risks
- `SECRET_MAXLEN` is a conservative upper bound, so the interface assumes known TLS secret size classes rather than an unbounded exporter model.
- The header offers no explicit error-reporting enum or status object; callers only receive boolean success/failure from write routines.
- Because the interface is global rather than per-connection, callers must understand that logging state is shared process-wide.

## Test/Build Signals
- The documented size constants provide exact boundary conditions for unit tests.
- The absence of backend-specific guards in the header is a build signal that the implementation must always link, even when only stub behavior is compiled.
- Comments explicitly document `SSLKEYLOGFILE` semantics and the TLS version assumptions behind `SECRET_MAXLEN`.
