# Research: sources/cmake/Utilities/cmcurl/lib/url.c

## Purpose
`url.c` is libcurl's transfer setup and connection selection engine. It owns `Curl_easy` initialization and teardown, turns the current request URL into a normalized connection template, applies proxy and credential policy, decides whether an existing connection can be reused, and starts per-transfer request state before protocol-specific work begins.

## Important APIs/data structures
- `Curl_open`, `Curl_close`, `Curl_init_userdefined`, and `Curl_freeset` manage `struct Curl_easy` lifetime and defaults.
- `Curl_connect` is the main entry point that resets request state, finds or creates a `struct connectdata`, and starts network setup.
- `parseurlandfillconn` populates `data->state.uh`, `data->state.up`, and the destination fields in `struct connectdata` from the working URL buffer.
- `url_create_needle` builds a temporary `struct connectdata` used as a fully-populated reuse key before either reusing or promoting it to a real connection.
- `create_conn_helper_init_proxy`, `parse_proxy`, `parse_proxy_auth`, `override_login`, `set_login`, `parse_connect_to_slist`, and `setup_connection_internals` apply proxy, auth, connect-to, alt-svc, and protocol setup policy.
- `Curl_conn_seems_dead` and `Curl_conn_upkeep` are connection health helpers used by reuse and keepalive logic.
- `Curl_conn_meta_set`, `Curl_conn_meta_get`, and `Curl_conn_meta_remove` expose a per-connection metadata hash.
- Core state comes from `struct Curl_easy`, `struct connectdata`, `struct UserDefined`, `struct UrlState`, `struct proxy_info`, and `struct urlpieces` from `urldata.h`.

## Control flow
`Curl_open` allocates and zero-initializes an easy handle, initializes hashes, dynamic buffers, request state, and default user options. `Curl_close` runs the inverse path, detaching from multi state if needed, freeing URL pieces, option-owned strings, metadata, and request/protocol resources.

For a transfer, `Curl_connect` hard-resets `data->req`, calls `url_find_or_create_conn`, and either reuses an already-connected transport or starts `Curl_conn_setup` and header initialization for a fresh network connection. `url_find_or_create_conn` depends on `url_create_needle`, which allocates a temporary connection object, parses the URL with `parseurlandfillconn`, folds in proxy settings, port overrides, credential overrides, `connect_to` rules, IDN conversion, and protocol-specific setup, then uses that normalized result as the reuse candidate key.

`parseurlandfillconn` is the main URL-to-connection bridge. It duplicates or creates a `CURLU` handle, applies default-scheme logic, normalizes the URL with `curl_url_set`/`curl_url_get`, copies decoded parts into `data->state.up`, moves hostname data into `conn`, optionally upgrades `http` to `https` through HSTS, looks up the protocol handler, imports credentials from the URL, and computes the effective remote port and path/query fields.

Reuse and liveness checks are layered. Matching helpers compare transport, proxy, SSL, auth, protocol, and multiplex constraints before reuse is accepted. `Curl_conn_seems_dead` first rejects stale connections by idle age or total age, then delegates to a protocol-specific dead-check callback when available, otherwise falls back to generic socket aliveness testing and rejects any connection with unread pending input. `Curl_conn_upkeep` rate-limits keepalive probes with `data->set.upkeep_interval_ms`.

## Dependencies
- Internal URL parsing API from `urlapi.c`/`urlapi-int.h` via `curl_url`, `curl_url_set`, `curl_url_get`, `curl_url_dup`, and `Curl_is_absolute_url`.
- Core state and constants from `urldata.h`, including easy/connection layout and defaults such as `READBUFFER_SIZE` and `DEFAULT_CONNCACHE_SIZE`.
- Connection pool, filters, and transport helpers from `conncache.h`, `cfilters.h`, `connect.h`, and related network modules.
- Protocol handler registry and implementations from headers such as `http.h`, `ftp.h`, `imap.h`, `smtp.h`, `ws.h`, and others.
- Security and policy helpers from `idn.h`, `hsts.h`, `http_proxy.h`, `altsvc.h`, `vtls/vtls.h`, and auth-related modules.
- Utility infrastructure including hashes, dynbufs, string parsing, logging, and request state helpers.

## Integration points
- Easy-handle lifecycle integrates with the public easy and multi APIs through `Curl_open`, `Curl_close`, and connection attach/detach behavior.
- URL normalization feeds protocol dispatch: `findprotocol` resolves the `Curl_scheme` handler that later drives `setup_connection`, disconnect, dead-check, and transfer execution.
- Proxy and credential decisions here directly influence HTTP proxy tunneling, SOCKS selection, `.netrc` behavior, SASL authzid, bearer auth, and redirect safety.
- Connection reuse logic integrates with the connection cache and multiplexed HTTP/2 or HTTP/3 behavior, including stream-priority tree maintenance when built with nghttp2.
- Metadata hash APIs let other subsystems hang connection-scoped state off `struct connectdata` without extending the base struct.

## Risks
- The file mixes parsing, policy, reuse heuristics, and lifecycle management, so subtle changes can break redirect auth scoping, proxy routing, or reuse eligibility in ways that are hard to isolate.
- Credential sourcing is priority-sensitive: URL, explicit options, and `.netrc` interact through `data->state.creds_from`, and regressions can leak or suppress auth across redirects.
- Reuse safety depends on many comparison helpers and transport flags; missing one dimension can cause connection sharing across incompatible TLS, proxy, auth, or protocol state.
- Liveness checks intentionally reject pending unread input on generic transports. Protocols that legitimately receive asynchronous frames must provide their own dead-check callback or risk false negatives on reuse.
- Memory ownership is fragmented across `data->state.up`, `data->state.aptr`, `conn`, and `CURLU` objects; cleanup ordering bugs can turn into leaks or double frees.

## Test/build signals
- The file is heavily feature-gated with `CURL_DISABLE_*`, `USE_HTTP2`, `USE_HTTP3`, `USE_NGHTTP2`, `USE_IPV6`, `USE_UNIX_SOCKETS`, `USE_SSL`, and auth-related build flags, so coverage needs multiple build variants.
- Embedded comments and `UNITTEST` references in dependent URL parsing code indicate targeted parser tests backstop some behavior, but `url.c` itself relies more on integration coverage than isolated unit tests.
- Logging via `infof`, `failf`, and `CURL_TRC_M` is a practical runtime signal for verifying reuse, proxy selection, HSTS upgrades, alt-svc rewrites, and dead-connection rejection during builds or test runs.
