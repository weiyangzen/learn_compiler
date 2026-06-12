# Research: sources/cmake/Utilities/cmcurl/lib/vtls/keylog.c

## Purpose
This file provides shared TLS key logging support for backends that can export handshake secrets. It implements `SSLKEYLOGFILE` handling, lifecycle management for the log file, and helper routines to write preformatted or structured key-log entries in NSS/OpenSSL-compatible format.

## Important APIs/Data Structures
- Static globals:
  - `keylog_file_fp`: process-global `FILE *` for the active key log.
  - `keylog_file_name`: cached pointer to the environment-provided filename.
- Lifecycle:
  - `Curl_tls_keylog_open()`
  - `Curl_tls_keylog_close()`
  - `Curl_tls_keylog_enabled()`
  - `Curl_tls_keylog_file_name()`
- Writers:
  - `Curl_tls_keylog_write_line(const char *line)`: append a validated line, adding a trailing LF if missing.
  - `Curl_tls_keylog_write(const char *label, const unsigned char client_random[CLIENT_RANDOM_SIZE], const unsigned char *secret, size_t secretlen)`: construct and append a standards-compatible key-log entry.
- Stub implementations for unsupported backend builds return disabled/null behavior.

## Control Flow
`Curl_tls_keylog_open()` lazily opens the log file once per process. It checks whether the file is already open, reads `SSLKEYLOGFILE` from the environment, opens the path in append-text mode, and adjusts buffering. On Windows it disables buffering entirely; elsewhere it requests line buffering.

`Curl_tls_keylog_write_line()` is the simpler output path. It validates that logging is enabled and the provided line is non-empty and small enough for the fixed buffer, appends a newline if necessary, NUL-terminates the local buffer, and writes with `fputs()`.

`Curl_tls_keylog_write()` handles the structured format used by TLS secret exporters. It validates the label length and secret length against compile-time maxima, hex-encodes the 32-byte client random and the variable-length secret into a fixed stack buffer, appends a newline, then writes the result with `fputs()`.

`Curl_tls_keylog_close()` closes the process-global file handle and clears it. If the build does not include OpenSSL, GnuTLS, wolfSSL, or rustls, the file compiles stub functions so callers can query key logging safely without feature-specific `#ifdef`s.

## Dependencies
- Compiles full functionality only when one of `USE_OPENSSL`, `USE_GNUTLS`, `USE_WOLFSSL`, or `USE_RUSTLS` is defined.
- Includes `vtls/keylog.h`, `escape.h`, and `curlx/fopen.h`.
- Uses `Curl_hexbyte()` for hex encoding and `curlx_fopen()` / `curlx_fclose()` for file operations.
- Depends on the process environment variable `SSLKEYLOGFILE`.

## Integration Points
- GnuTLS explicitly calls `Curl_tls_keylog_open()` and installs a keylog callback in `gtls.c`.
- Any supported TLS backend can call `Curl_tls_keylog_write()` with backend-exported secrets without needing to duplicate file-handling logic.
- `Curl_tls_keylog_close()` is called during backend/global cleanup, ensuring the shared file is closed even if multiple TLS backends can use it.

## Risks
- The file handle and filename are process-global and unsynchronized. The code avoids `fprintf()` because of thread-safety concerns, but concurrent writers still share a global `FILE *`.
- `keylog_file_name` stores the raw pointer returned by `getenv()`, so its lifetime is tied to process environment stability.
- Both write helpers use fixed-size buffers and reject oversized lines or secrets. That is defensive, but backends must stay within the declared maxima.
- Silent success/failure signaling is only boolean; callers do not get detailed I/O error information.

## Test/Build Signals
- Backend support is clearly macro-gated; unsupported builds still provide disabled stubs, which is a useful link-time compatibility signal.
- The comments encode concrete format assumptions such as maximum valid line length and TLS secret size bounds, which are direct test targets.
- The Windows/non-Windows buffering split is a platform-specific build signal that can affect flush behavior during runtime validation.
