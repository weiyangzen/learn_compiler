# Research: sources/cmake/Utilities/cmcurl/lib/getinfo.c

## Purpose
Implements curl’s internal `Curl_getinfo()` dispatcher and `Curl_initinfo()` reset routine. This file translates `CURLINFO_*` queries into reads from `Curl_easy`, connection, TLS, cookie, and progress state, while handling type dispatch and some debug overrides.

## Important APIs/Data Structures
- `Curl_initinfo(struct Curl_easy *data)`: resets session statistics and informational fields before or between transfers.
- `Curl_getinfo(struct Curl_easy *data, CURLINFO info, ...)`: central typed dispatcher behind `curl_easy_getinfo`.
- Internal typed helpers:
  - `getinfo_char`
  - `getinfo_long`
  - `getinfo_offt`
  - `getinfo_double`
  - `getinfo_slist`
  - `getinfo_socket`
- Key data read paths:
  - `data->progress`
  - `data->info`
  - `data->state`
  - `data->conn`
  - `data->tsi`

## Control Flow
- `Curl_initinfo()`:
  - zeroes or resets timing/progress counters,
  - clears HTTP/auth/proxy/result fields,
  - frees old `contenttype` and `wouldredirect`,
  - clears primary connection address info,
  - resets retry/protocol/proxy flags,
  - frees SSL certificate info when SSL is enabled.
- `Curl_getinfo()`:
  - validates `data`,
  - extracts the `CURLINFO_TYPEMASK`,
  - chooses the corresponding typed helper,
  - reads the output pointer from varargs and fills it if non-null,
  - returns `CURLE_UNKNOWN_OPTION` or `CURLE_BAD_FUNCTION_ARGUMENT` for mismatches.
- Typed helper behavior:
  - `getinfo_char()` exposes strings such as effective URL/method, content type, FTP entry path, redirect target, IPs, scheme, and CA defaults.
  - `getinfo_long()` returns status codes, auth bitmasks, ports, proxy errors, HTTP version, protocol, and legacy socket values, including range clamping where needed.
  - `getinfo_offt()` returns 64-bit sizes, speeds, timestamps, IDs, and retry-after values.
  - `getinfo_double()` returns time and size/speed values converted to seconds or doubles.
  - `getinfo_slist()` exposes SSL engines, cookie lists, certinfo, and TLS session/SSL backend internals.
  - `getinfo_socket()` returns the active socket.
- In debug builds, selected values can be overridden through `CURL_TIME` and `CURL_DEBUG_SIZE` environment variables.

## Dependencies
- `urldata.h`, `bufref.h`, `connect.h`, `cfilters.h`
- `vtls/vtls.h` for certificate and TLS session information
- `curlx/strparse.h` for debug env parsing
- Higher-level functions such as `Curl_getconnectinfo`, `Curl_conn_get_ssl_info`, `Curl_ssl_engines_list`, and `Curl_cookie_list`

## Integration Points
- This file underpins `curl_easy_getinfo` behavior for every protocol.
- FTP specifically feeds `CURLINFO_FTP_ENTRY_PATH` through `data->state.most_recent_ftp_entrypath`, set in `ftp.c`.
- TLS backends expose session internals through the `CURLINFO_TLS_SESSION` / `CURLINFO_TLS_SSL_PTR` path.

## Risks
- The function is a central compatibility surface; changing return semantics or pointer lifetimes can break public API expectations.
- Some outputs expose pointers into internal storage with limited lifetime, especially TLS session info and FTP entry paths.
- Legacy long-return variants can truncate wider values on platforms where `long` is smaller than `curl_off_t` or socket types.

## Test/Build Signals
- Behavior is naturally covered by broad `easy_getinfo` tests.
- Debug environment override branches need dedicated build/test coverage because they are compile-guarded and easy to miss.
- SSL-enabled and SSL-disabled builds expose different branches for cert and session info.
