# Research: sources/cmake/Utilities/cmcurl/lib/doh.c

## Purpose
Implements DNS-over-HTTPS resolution: building DNS wire-format queries, launching internal sub-transfers to the configured DoH endpoint, collecting and decoding DNS responses, converting them into `Curl_addrinfo` and cache entries, and optionally parsing HTTPS RR data.

## Important APIs/data structures
- Request path: `doh_req_encode`, `doh_probe_run`, `Curl_doh`.
- Response path: `doh_probe_done`, `doh_resp_decode`, `doh2ai`, `Curl_doh_take_result`, `Curl_doh_cleanup`.
- Parsing helpers: `doh_skipqname`, `doh_get16bit`, `doh_get32bit`, `doh_store_a`, `doh_store_aaaa`, `doh_store_cname`, `doh_rdata`.
- HTTPS RR helpers under `USE_HTTPSRR`: `doh_store_https`, `doh_decode_rdata_name`, `doh_resp_decode_httpsrr`.
- State objects declared in [`doh.h`](sources/cmake/Utilities/cmcurl/lib/doh.h): `doh_request`, `doh_response`, `doh_probes`, `dohentry`.

## Control flow
- `Curl_doh()` allocates `struct doh_probes`, initializes response buffers, records `sub_xfer_done = doh_probe_done`, and spawns one internal easy handle per requested record type (`A`, `AAAA`, optionally `HTTPS`).
- `doh_probe_run()` encodes the DNS query, creates an internal easy handle with `Curl_open()`, configures it for POSTing `application/dns-message`, inherits selected SSL/debug/share settings from the master handle, stores `doh_request` metadata on the sub-handle, and adds it to the master multi handle.
- `doh_probe_write_cb()` accumulates the HTTP response body into the request-local dynbuf.
- `doh_probe_done()` is invoked when a sub-transfer completes; it looks up the current async resolve by id, copies the accumulated body into the owning `doh_probes` slot, decrements `pending`, and marks the master transfer dirty when the last probe finishes.
- `Curl_doh_take_result()` is polled by the resolver path. If probes are still pending, it returns `CURLE_AGAIN`. Once complete, it removes/cleans the sub-handles, decodes each wire response with `doh_resp_decode()`, builds a merged `dohentry`, converts addresses with `doh2ai()`, wraps them in a DNS cache entry, optionally decodes HTTPS RR data, inserts the result into the DNS cache, and returns the cache entry.
- `doh_resp_decode()` validates the DNS header, walks questions/answers/authority/additional sections, enforces acceptable type/class constraints, tracks minimum TTL, and stores supported RDATA.

## Dependencies
- Resolver and URL internals: `urldata.h`, `curl_addrinfo.h`, `url.h`, `connect.h`, `urlapi-int.h`.
- Multi/easy integration: `multiif.h`, `Curl_open`, `curl_easy_setopt`, `curl_multi_add_handle`.
- DNS cache integration: `Curl_dnscache_mk_entry`, `Curl_dnscache_add`.
- HTTPS RR support via `httpsrr.h`.
- `escape.h` for hex diagnostics, dynbuf helpers, trace helpers.

## Integration points
- Activated when `data->set.str[STRING_DOH]` is configured and resolver logic chooses DoH.
- Uses per-handle metadata keys `CURL_EZM_DOH_PROBE` and the async resolver id to correlate sub-transfers back to the current resolve operation.
- Populates the shared DNS cache so later lookups reuse DoH results.
- Shares SSL verifier configuration and CA material with the parent transfer, but intentionally does not inherit private data or proxy SSL settings.

## Risks
- The implementation multiplexes resolver state across internal easy handles and the parent multi handle; lifecycle mistakes can leak or orphan sub-transfers.
- Several parse paths intentionally reject malformed or unexpected record layouts; interoperability bugs may surface as hard resolve failures.
- `doh_probe_run()` maps any `doh_req_encode()` failure to `CURLE_OUT_OF_MEMORY`, which compresses multiple root causes into one libcurl error.
- HTTPS RR decoding assumes sorted parameter codes and rejects malformed length/order; this is strict by design.

## Test/build signals
- Multiple `UNITTEST` hooks exist for request encoding, response decoding, entry init/cleanup, and HTTPS RR decoding.
- Rich verbose tracing (`CURL_TRC_DNS`, `infof`) is available for runtime analysis.
- Behavior is heavily feature-gated by `CURL_DISABLE_DOH`, `USE_IPV6`, `USE_HTTPSRR`, `DEBUGBUILD`, and `CURLVERBOSE`.
