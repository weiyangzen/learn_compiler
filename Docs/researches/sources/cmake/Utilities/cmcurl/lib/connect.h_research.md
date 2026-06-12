# Research: sources/cmake/Utilities/cmcurl/lib/connect.h

## Purpose
Declares the generic connection-management APIs and constants that higher layers use to reason about timeouts, shutdown, close policy, setup-filter insertion, and connection metadata.

## Important APIs/Data Structures
- ALPN helpers: `Curl_alpn2alpnid()` and `Curl_str2alpnid()`.
- Timeout/shutdown APIs: `Curl_timeleft_ms()`, `Curl_shutdown_start()`, `Curl_shutdown_timeleft()`, `Curl_conn_shutdown_timeleft()`, `Curl_shutdown_clear()`, and `Curl_shutdown_started()`.
- Connection metadata helpers: `Curl_getconnectinfo()` and `Curl_addr2string()`.
- Connection close policy: `Curl_conncontrol()` plus the `streamclose`, `connclose`, and `connkeep` macros.
- Setup helpers: `Curl_cf_setup_insert_after()` and `Curl_conn_setup()`.
- Misc helpers: `Curl_conn_set_multiplex()`, `Curl_conn_get_unix_path()`, and exported `Curl_cft_setup`.

## Control Flow
- The header itself is declarative, but it defines the entry points that drive connection setup and timeout policy across the rest of the stack.
- `Curl_conn_setup()` is the main chain-construction API; callers use it before `Curl_conn_connect()`.
- The close-control macros funnel all callers toward `Curl_conncontrol()` so close-state transitions stay centralized.

## Dependencies
- Includes `hostip.h` and `curlx/timeval.h`.
- Forward-declares `Curl_dns_entry`, `ip_quadruple`, and `Curl_str`.

## Integration Points
- Shared by connection filters, socket code, proxy/TLS setup code, and higher transfer logic.
- Works alongside `cfilters.h`: this header declares setup-time decisions, while `cfilters.h` declares steady-state filter-chain mechanics.
- The UNIX-socket helper bridges connection metadata to paths used by socket-level code and proxy handling.

## Risks
- The API surface is small but central; misuse of `Curl_conncontrol()` or misunderstanding timeout semantics would affect many protocols.
- Some declarations are only meaningful when specific features are compiled in, so callers need to obey build guards and behavior assumptions.

## Test/Build Signals
- Exposes constants `DEFAULT_CONNECT_TIMEOUT` and `DEFAULT_SHUTDOWN_TIMEOUT_MS`, which are useful reference points for timeout-oriented tests.
- Integration builds that exercise setup, connect-only retrieval, and shutdown timing are the main validation path for this header’s contract.
