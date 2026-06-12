# Research: sources/cmake/Utilities/cmcurl/lib/ftp.h

## Purpose
Declares the public-facing pieces of curl’s internal FTP protocol module needed by the rest of the library: the protocol handler object, connection-match helper, file-method mode enum, and default accept timeout constant.

## Important APIs/Data Structures
- `extern const struct Curl_protocol Curl_protocol_ftp`
- `bool ftp_conns_match(struct connectdata *needle, struct connectdata *conn)`
- `typedef enum curl_ftpfile`
  - `FTPFILE_MULTICWD`
  - `FTPFILE_NOCWD`
  - `FTPFILE_SINGLECWD`
- `DEFAULT_ACCEPT_TIMEOUT`

## Control Flow
- No runtime logic in the header itself.
- The `curl_ftpfile` values drive `ftp_parse_url_path()` behavior in `ftp.c`, selecting how aggressively curl issues `CWD` commands before file operations.
- `ftp_conns_match()` is used by connection reuse decisions to ensure FTP-specific settings are compatible.

## Dependencies
- `curl_setup.h`
- `struct Curl_protocol` and `struct connectdata` definitions from the wider curl core included downstream.
- FTP declarations are gated by `CURL_DISABLE_FTP`, but `DEFAULT_ACCEPT_TIMEOUT` remains outside that guard.

## Integration Points
- `url` / connection-cache logic uses `ftp_conns_match()` during reuse decisions.
- User option `CURLOPT_FTP_FILEMETHOD` maps semantically onto `curl_ftpfile`.
- Protocol dispatch tables refer to `Curl_protocol_ftp`.

## Risks
- The header is small, but enum semantics are protocol-significant; changing meanings would affect path resolution, server compatibility, and performance.
- Keeping `DEFAULT_ACCEPT_TIMEOUT` outside the FTP guard means consumers can still reference it in non-FTP builds, which is intentional but easy to overlook.

## Test/Build Signals
- Build signals are simple: FTP-enabled builds must resolve the handler and matcher.
- Runtime validation is indirect through FTP connection reuse and file-method behavior tests.
