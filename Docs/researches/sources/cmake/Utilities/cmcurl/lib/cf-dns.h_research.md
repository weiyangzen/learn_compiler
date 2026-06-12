# Research: sources/cmake/Utilities/cmcurl/lib/cf-dns.h

## Purpose
This header declares the DNS connection-filter API used by connection setup code to add or query resolution stages.

## Important APIs/Data Structures
- `Curl_cf_dns_add` adds a DNS filter to a connection socket slot.
- `Curl_cf_dns_insert_after` inserts a DNS filter inside an existing filter chain.
- `Curl_conn_dns_result` queries completion status.
- `Curl_conn_dns_get_ai` and `Curl_cf_dns_get_ai` expose resolved addresses by family/index.
- Under `USE_HTTPSRR`, `Curl_conn_dns_get_https` and `Curl_conn_dns_resolved_https` expose HTTPS RR state.
- `extern struct Curl_cftype Curl_cft_dns` publishes the filter type.

## Control Flow
No executable logic lives here, but the API shape reveals the intended lifecycle: create a filter, poll connection progress, then inspect results or partial address families through the filter chain. Macro fallbacks return `NULL` or `TRUE` for HTTPS RR helpers when the feature is absent.

## Dependencies
- Includes `curl_setup.h`.
- Forward-declares `Curl_easy`, `connectdata`, `Curl_dns_entry`, and `Curl_addrinfo`.

## Integration Points
- Bridges resolver internals to the connection-filter framework.
- Enables downstream code to consume DNS answers without directly coupling to the async backend implementation.
- The split between connection-level and filter-level getters supports both top-of-chain consumers and code working from an intermediate filter pointer.

## Risks
- Callers must understand that getters may return partial or in-progress state rather than a final completed answer.
- The header exposes feature-gated helpers, so build configurations without HTTPS RR need disciplined fallback handling.

## Test/Build Signals
- Separate APIs for completion status and address retrieval show that resolution progress is observable and expected to be tested independently from final connect success.
