# Research: sources/cmake/Utilities/cmcurl/lib/urldata.h

## Purpose
`urldata.h` is the central internal state header for libcurl. It defines the core easy-handle, connection, request-configuration, and per-transfer state structures that almost every transport and protocol module shares, including the URL and authentication fields used by `url.c`, `urlapi.c`, and the SASL auth helpers.

## Important APIs/data structures
- Buffer and sizing constants such as `CURL_MAX_INPUT_LENGTH`, `READBUFFER_SIZE`, `UPLOADBUFFER_DEFAULT`, and `DEFAULT_CONNCACHE_SIZE`.
- Transport callback typedefs `Curl_send` and `Curl_recv`.
- TLS and auth-related structs including `ssl_primary_config`, `ssl_config_data`, `ssl_general_config`, `digestdata`, and `auth`.
- Connection-state types:
  - `struct ConnectBits` packs booleans for proxying, reuse, multiplexing, tunnel state, alt-svc, DNS resolution, shutdown progress, and more.
  - `struct hostname` stores `name`, `encalloc`, and `rawalloc` variants for host ownership and IDN conversion.
  - `struct proxy_info` wraps proxy hostname, port, type, and credentials.
  - `struct connectdata` is the canonical connection object, containing host/proxy endpoints, sockets and filters, TLS config, auth state, connection metadata hash, transport intent, lifetime timestamps, and attachment counts.
- URL and transfer-state types:
  - `struct urlpieces` stores copied URL components for the active request.
  - `struct UrlState` holds mutable per-transfer/per-session state such as parsed URL handle `uh`, request URL buffers, auth state, redirects, retry counts, headers, cookies, range handling, and dynamic strings in `aptr`.
  - `struct UserDefined` holds user-configured options such as callbacks, headers, protocols, timeouts, ports, TLS settings, proxy strings, auth choices, and many boolean knobs.
  - `struct Curl_easy` combines `UserDefined`, `UrlState`, request state, connection attachment, share/multi relationships, and handle metadata.
- HTTP/2 or HTTP/3 priority structures: `struct Curl_data_prio_node` and `struct Curl_data_priority`.

## Control flow
Although `urldata.h` is declarative, its structure layout defines libcurl's control boundaries. `UserDefined` contains mostly stable configuration written by `curl_easy_setopt`-style flows. `UrlState` contains mutable runtime state that is reset or rewritten during each transfer, redirect, or auth negotiation. `connectdata` contains reusable connection-scoped state intended to survive across multiple compatible transfers. `Curl_easy` ties those scopes together and is the object passed through most internal call chains.

Modules like `url.c` follow these ownership rules directly: defaults are seeded into `data->set`, parsed URL parts and credential copies live under `data->state`, and reusable network attributes are promoted into `data->conn`. The presence of macros like `CONN_INUSE(c)` and flags inside `ConnectBits` also defines when a connection is eligible for pooling, multiplexing, or shutdown.

## Dependencies
- Built on shared portability macros and public curl types included before this header.
- Referenced by a large set of internal modules including URL parsing, HTTP, FTP, TLS, resolver, proxy, connection-filter, and authentication code.
- Holds forward declarations and type references for multi, share, headers, cookies, MIME, tracing, HSTS, alt-svc, and protocol-specific features.

## Integration points
- `url.c` consumes `Curl_easy`, `UrlState`, `connectdata`, `proxy_info`, `hostname`, and `urlpieces` directly for parsing, reuse, and cleanup.
- `urlapi.c` relies on constants like `CURL_MAX_INPUT_LENGTH` and on protocol lookup semantics that ultimately populate fields described here.
- `vauth/cleartext.c` and `vauth/cram.c` interact with authentication-related state indirectly through `bufref` outputs and the credential fields in `connectdata` or `UrlState`.
- Nearly every protocol implementation integrates through the callbacks, flags, and embedded structs in `connectdata` and `UserDefined`.

## Risks
- This header is a high-coupling hotspot. Small field, flag, or ownership changes can create compile breakage or subtle runtime regressions across many unrelated modules.
- The distinction between `UserDefined`, `UrlState`, and `connectdata` is essential but easy to violate; storing mutable transfer state in the wrong struct can break reuse, redirects, or thread-safety assumptions around shared caches.
- Many feature flags (`CURL_DISABLE_*`, `USE_HTTP2`, `USE_HTTP3`, `USE_OPENSSL`, `USE_IPV6`, `USE_UNIX_SOCKETS`, and others) change struct layout and available fields, increasing the chance of configuration-specific bugs.
- Bitfields in `ConnectBits`, `UrlState`, and `UserDefined` encode nuanced policy. A single incorrectly toggled bit can alter proxying, auth, redirect, multiplex, or socket behavior far from the change site.

## Test/build signals
- This file's correctness is primarily signaled by broad build success across feature matrices and by integration tests spanning protocols, proxies, redirects, auth, and connection reuse.
- Structural regressions often surface as compile errors, ABI mismatches inside the library, or sanitizer findings around ownership and lifetime bugs.
- Runtime traces that include connection IDs, reuse markers, auth state, and URL-derived settings are useful validation because the structs here carry the data printed by many subsystems.
