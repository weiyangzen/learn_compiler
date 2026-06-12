# Research: sources/cmake/Utilities/cmcurl/lib/dnscache.c

## Purpose
Implements libcurl’s DNS cache, including lookup, insertion, pruning, reference counting, negative caching, optional address shuffling, HTTPS RR attachment, and parsing of `CURLOPT_RESOLVE` overrides.

## Important APIs/data structures
- `struct Curl_dns_entry` and `struct Curl_dnscache` are declared in [`dnscache.h`](sources/cmake/Utilities/cmcurl/lib/dnscache.h).
- Core APIs: `Curl_dnscache_get`, `Curl_dnscache_add`, `Curl_dnscache_add_negative`, `Curl_dns_entry_link`, `Curl_dns_entry_unlink`, `Curl_dnscache_init`, `Curl_dnscache_destroy`, `Curl_dnscache_prune`, `Curl_dnscache_clear`, `Curl_loadhostpairs`.
- Constructors: `Curl_dnscache_mk_entry`, `Curl_dnscache_mk_entry2`.
- HTTPS RR integration: `Curl_dns_entry_set_https_rr`.
- Unit-test-visible helper: `dns_shuffle_addr`.

## Control flow
- Cache keys are normalized by `create_dnscache_id()` as lowercase `host:port`.
- `dnscache_get()` chooses the active cache from share or multi state, takes share locks when needed, and `fetch_addr()` enforces staleness, requested query-type coverage, and negative-cache behavior.
- Pruning walks the hash with `Curl_hash_clean_with_criterium`, doubles the effective age for negative entries, and can tighten the age threshold further if the cache exceeds `MAX_DNS_CACHE_SIZE`.
- Entry creation allocates one flexible object containing metadata plus copied hostname, adopts one or two address lists, stamps timestamps, derives `dns_responses` by family, and optionally shuffles addresses.
- Reference counts represent both cache ownership and external borrowers. Hash destruction paths decrement via `dnscache_entry_dtor`; direct users call `Curl_dns_entry_unlink()`.
- `Curl_loadhostpairs()` parses `CURLOPT_RESOLVE` entries, handling deletion syntax (`-host:port`), non-permanent overrides (`+host:port:...`), wildcard hostnames (`*`), IPv4/IPv6 literal lists, and replacement of old cache entries.

## Dependencies
- `hash.h`, `curl_share.h`, `hostip.h`, `progress.h`, `rand.h`, `strcase.h`.
- `curl_addrinfo.h` for address objects.
- `httpsrr.h` when `USE_HTTPSRR` is enabled.
- String and IP parsing helpers from `curlx/inet_*`, `curlx/strcopy.h`, and `curlx/strparse.h`.

## Integration points
- Used by hostname resolution logic and DoH result materialization.
- Integrates with shared handles via `Curl_share_lock`/`Curl_share_unlock`.
- Consumes `data->state.resolve` from `CURLOPT_RESOLVE`.
- Optional address shuffling ties cache creation to random generation and connection behavior.

## Risks
- Reference counting spans hash ownership, shared caches, and caller links; mismatched unlinking leaks or prematurely frees entries.
- Negative entries age twice as fast by design; callers must tolerate different retention semantics for failures.
- `CURLOPT_RESOLVE` parsing is permissive but intricate, especially for bracketed IPv6 and wildcard entries.
- Feature flags (`USE_IPV6`, `USE_HTTPSRR`, `CURL_DISABLE_SHUFFLE_DNS`) materially change stored metadata and behavior.

## Test/build signals
- Contains multiple unit-test hooks (`dns_shuffle_addr`) and clear seam points for staleness, negative cache, and resolve-entry parsing tests.
- Extensive tracing via `CURL_TRC_DNS` and `infof` provides runtime diagnostics.
- Cache behavior depends on shared-handle locking and feature macros, so matrix builds matter.
