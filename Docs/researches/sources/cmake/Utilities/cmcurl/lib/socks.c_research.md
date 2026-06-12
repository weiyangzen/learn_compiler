# Research: sources/cmake/Utilities/cmcurl/lib/socks.c

## Purpose
Implements curl's SOCKS proxy connection filter, including SOCKS4, SOCKS4A, SOCKS5, optional username/password authentication, optional GSSAPI authentication handoff, and local or remote hostname resolution strategies.

## Important APIs/Data Structures
- `enum socks_state_t` defines the nonblocking connect/auth/request state machine.
- `struct socks_ctx` stores per-filter state: I/O buffer queue, destination host/port, credentials, proxy type, resolution mode, and terminal proxy result code.
- `Curl_blockread_all()` is a blocking helper used by GSSAPI/SSPI code.
- `struct Curl_cftype Curl_cft_socks_proxy` exports the filter implementation.
- `Curl_cf_socks_proxy_insert_after()` allocates the context and inserts the SOCKS filter into the connection filter chain.

## Control Flow
- `socks_proxy_cf_connect()` first asks the lower TCP/DNS filter to connect, then advances either `socks4_connect()` or `socks5_connect()`.
- `socks4_connect()` builds the request, optionally resolves IPv4 locally, flushes buffered bytes, and validates the 8-byte server reply.
- `socks5_connect()` performs method negotiation, optional GSSAPI or username/password authentication, request construction, optional DNS resolution, and variable-length reply parsing.
- Shared helpers `socks_flush()` and `socks_recv()` implement nonblocking buffer-based send/receive loops over the next filter.
- `socks_cf_adjust_pollset()` changes poll direction based on the current SOCKS phase so the upper event loop waits for writable sockets during request transmission and readable sockets otherwise.

## Dependencies
- Depends on curl connection-filter infrastructure from `cfilters.h`, `connect.h`, and `cf-dns.h`.
- Uses `bufq` for staged nonblocking I/O.
- Uses `curl_addrinfo` and `Curl_cf_dns_*` helpers for local DNS resolution inside the filter chain.
- GSSAPI/SSPI support is compiled in through `socks.h` and delegated to companion files.

## Integration Points
- Central integration point between proxy configuration on `Curl_easy` and lower transport filters.
- Reports proxy-specific failures through `CURLE_PROXY` and `data->info.pxcode`.
- Implements filter queries such as `CF_QUERY_HOST_PORT` and `CF_QUERY_ALPN_NEGOTIATED`.
- Leaves actual socket send/receive operations to the next filter, so it composes cleanly with TLS, DNS, and TCP layers.

## Risks
- The state machine is dense and heavily conditional; sequencing bugs can surface only under specific combinations of SOCKS version, auth mode, DNS mode, and IP family.
- Length checks on usernames, passwords, and hostnames are security-relevant because SOCKS packet fields are byte-sized.
- GSSAPI authentication currently rejects per-message protection after connect if `socks5_gssapi_enctype` is nonzero, so behavior is intentionally incomplete for protected data channels.
- Local DNS resolution is inserted dynamically as another filter, which makes cleanup and poll behavior sensitive to connection-filter ordering.

## Test/Build Signals
- Entire file is gated by `#ifndef CURL_DISABLE_PROXY`.
- Optional code paths depend on `HAVE_GSSAPI`, `USE_WINDOWS_SSPI`, and `USE_IPV6`.
- Verbose/debug builds expose state names through `cf_socks_statename` and `CURL_TRC_CF`.
- No explicit unit-test annotations appear in this file.
