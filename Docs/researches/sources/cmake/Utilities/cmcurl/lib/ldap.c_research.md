# Research: sources/cmake/Utilities/cmcurl/lib/ldap.c

## Purpose
`ldap.c` implements libcurl's non-OpenLDAP LDAP transfer path. Its main job is to parse an LDAP URL, open and bind an LDAP session, perform a synchronous search, and serialize entries and attributes into curl's client output stream.

## Important APIs and Data Structures
- `ldap_do()` is the core transfer routine. It performs URL parsing, connection setup, bind, search, result traversal, serialization, and teardown.
- `struct ldap_urldesc` is conditionally defined when the platform LDAP library lacks `ldap_url_parse()`. It mirrors the fields curl needs from an LDAP URL.
- `ldap_url_parse_low()` and `ldap_free_urldesc_low()` are the local fallback parser/free helpers when `HAVE_LDAP_URL_PARSE` is absent.
- `ldap_win_bind_auth()` and `ldap_win_bind()` implement Windows-specific authentication selection across basic, negotiate, NTLM, and digest.
- `Curl_ldap_version()` exposes a build/version string for the selected LDAP backend.

## Control Flow
- Compilation begins by selecting this file only when LDAP is enabled and `USE_OPENLDAP` is not defined.
- `ldap_do()` parses the request URL with either the platform parser or curl's fallback parser.
- It derives the target host/port and determines whether the socket is already in an SSL/TLS scheme (`ldap` vs `ldaps`).
- The code initializes an LDAP session with `ldap_init()` or `ldap_sslinit()`, configures network timeout and protocol version, then configures certificate handling for secure connections where supported.
- Bind is attempted first with LDAPv3; on cleartext failures it retries under LDAPv2.
- A synchronous `ldap_search_s()` fetches entries, then nested loops walk entries, DNs, attributes, and values.
- Binary attributes ending in `;binary` are base64-encoded before being written; other values are streamed directly to the client.
- Cleanup always frees search results, URL descriptors, LDAP sessions, and converted Windows strings, then marks the connection as non-reusable.

## Dependencies
- Platform LDAP APIs come from `winldap.h`/`winber.h` or `ldap.h` plus optional `lber.h` and `ldap_ssl.h`.
- Curl-side integration depends on `urldata.h`, `sendf.h`, `transfer.h`, `progress.h`, `connect.h`, and `bufref.h`.
- URL/data conversion helpers come from `curlx/strparse.h`, `curlx/multibyte.h`, and `curlx/base64.h`.
- The implementation uses `Curl_conn_get_ip_info()` and `Curl_client_write()` instead of lower-level socket handling.

## Integration Points
- The file serializes LDAP results directly into the transfer body using `Curl_client_write()`, so callers see a textual dump of DNs and attributes rather than a structured LDAP object model.
- Authentication behavior is influenced by curl's request settings such as `data->set.httpauth`, `data->set.use_ssl`, CA file settings, and configured username/password.
- Connection lifecycle integration is explicit: after work completes the code calls `Curl_xfer_setup_nop()` and `connclose()` to disable reuse.

## Risks
- The implementation is synchronous and search-oriented; large result sets or slow servers will block inside `ldap_search_s()` and result traversal.
- TLS support is fragmented by backend macros, with multiple branches that fail hard when required features are absent.
- Result serialization assumes a text-oriented consumer; binary handling only special-cases attributes whose names end with `;binary`.
- The file contains extensive platform-specific branches, especially on Windows, so behavior parity across LDAP SDKs is a maintenance risk.
- URL parsing fallback code must stay behaviorally aligned with platform parsers or users may see backend-dependent results.

## Test/Build Signals
- The file is excluded when `CURL_DISABLE_LDAP` or `USE_OPENLDAP` is defined.
- Build-time feature macros such as `HAVE_LDAP_URL_PARSE`, `USE_WIN32_LDAP`, `HAVE_LDAP_SSL`, `LDAP_OPT_X_TLS`, `USE_WINDOWS_SSPI`, `USE_SPNEGO`, and `USE_NTLM` materially change behavior.
- `Curl_ldap_version()` is a concrete build signal that the module can report its selected LDAP backend details.
- No unit test annotations appear in this file; validation signals are mostly compile-time branching and runtime info/fail logs.
