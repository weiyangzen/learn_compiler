# Research: sources/cmake/Utilities/cmcurl/lib/openldap.c

## Purpose
`openldap.c` implements libcurl's OpenLDAP-backed LDAP/LDAPS protocol handler. It validates LDAP URLs early, drives connection setup and authentication, issues directory searches, formats search results into client-visible text, and optionally layers libcurl TLS over the OpenLDAP socket buffer.

## Important APIs/Data Structures
- `ldapstate` is the protocol state machine for SSL/TLS setup, SASL mechanism discovery, SASL exchange, and simple bind fallback.
- `struct ldapconninfo` stores per-connection LDAP runtime state: `LDAP *ld`, SASL state, active message id, protocol kind, SSL send/recv shims, and the latest server SASL credential.
- `struct ldapreqinfo` stores per-request search state, mainly the outstanding LDAP message id and entry count.
- `oldap_connect`, `oldap_connecting`, `oldap_do`, `oldap_done`, and `oldap_disconnect` are the main `Curl_protocol` hooks.
- `oldap_perform_mechs`, `oldap_perform_sasl`, and `oldap_perform_bind` choose and launch authentication work.
- `oldap_recv` is the data path for search result consumption; it turns LDAP entries into textual output and base64-encodes binary attribute values.
- `Curl_ldap_version` exposes LDAP library vendor/version information for diagnostics.

## Control Flow
- Setup starts in `oldap_setup_connection`, which only performs an early URL parse via `ldap_url_parse`.
- `oldap_connect` allocates connection metadata, initializes SASL, parses URL login options, binds the existing libcurl socket into an OpenLDAP handle with `ldap_init_fd`, sets LDAP options, and then chooses one of: direct SSL, STARTTLS, SASL mechanism lookup, or simple bind.
- `oldap_connecting` polls `ldap_result` for the active LDAP message and dispatches by `ldapstate`. It handles version-3 failure fallback to LDAPv2 simple bind when permitted.
- During SASL or bind completion, response helpers (`oldap_state_mechs_resp`, `oldap_state_sasl_resp`, `oldap_state_bind_resp`) parse LDAP replies, update `data->info.httpcode`, and either continue negotiation or stop the connect phase.
- `oldap_do` reparses the LDAP URL, issues `ldap_search_ext`, stores request metadata, and hands receive ownership to the transfer layer with `Curl_xfer_setup_recv`.
- `oldap_recv` repeatedly consumes `ldap_result` messages for that search. Search entries are emitted as `DN:` plus attributes; search completion maps LDAP result codes to success, size-limit info, or `CURLE_LDAP_SEARCH_FAILED`.
- `oldap_done` abandons any still-running search on request teardown. `oldap_disconnect` unbinds the LDAP session.

## Dependencies
- OpenLDAP C APIs: `ldap_init_fd`, `ldap_result`, `ldap_parse_result`, `ldap_search_ext`, `ldap_sasl_bind`, `ldap_start_tls`, `ldap_unbind_ext`, `ldap_abandon_ext`.
- libcurl core types and helpers from `urldata.h`, `transfer.h`, `url.h`, `sendf.h`, `cfilters.h`, `connect.h`, `bufref.h`, `curl_sasl.h`, `curlx/base64.h`, and `vtls/vtls.h`.
- TLS integration depends on `USE_SSL` and the custom `Sockbuf_IO_Desc` callbacks that re-route OpenLDAP I/O through libcurl's TLS stack.

## Integration Points
- Registered as `Curl_protocol_ldap`, so `protocol.c` scheme lookup can bind `ldap` and `ldaps` URLs to this implementation.
- Reuses libcurl SASL machinery through the `saslldap` descriptor instead of implementing mechanism selection locally.
- Shares `Curl_easy` and `connectdata` metadata storage using `Curl_meta_set` and `Curl_conn_meta_set`.
- Exposes LDAP library version strings to higher-level diagnostics via `Curl_ldap_version`.

## Risks
- The connection code depends on subtle coordination between OpenLDAP's async message model and libcurl's state machine; incorrect `msgid` handling would leak operations or misassociate replies.
- TLS support is invasive: the code temporarily installs libcurl send/recv handlers into OpenLDAP sockbufs. Any mismatch between OpenLDAP expectations and libcurl filter behavior can break STARTTLS or LDAPS reuse.
- Search result rendering treats some values as binary and base64-encodes them. Misclassification could alter output fidelity for edge-case attribute encodings.
- LDAPv2 fallback only occurs under narrow conditions; changes to SSL/SASL policy could accidentally remove compatibility with older servers.

## Test/Build Signals
- Entire file is compiled only when LDAP support uses OpenLDAP (`!CURL_DISABLE_LDAP && USE_OPENLDAP`).
- SSL branches are gated by `USE_SSL`; `ldaps` scheme support additionally depends on build-time LDAP SSL capability elsewhere.
- Debug tracing can be enabled with `CURL_OPENLDAP_TRACE` in debug builds.
- No dedicated unit hooks are present in this file; confidence comes from protocol integration tests, LDAP feature builds, and runtime diagnostics via `data->info.httpcode` and `Curl_ldap_version`.
