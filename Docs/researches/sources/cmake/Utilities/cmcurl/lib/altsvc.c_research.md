# Research: sources/cmake/Utilities/cmcurl/lib/altsvc.c

## Purpose
This file implements libcurl's Alt-Svc cache: parsing `Alt-Svc:` response headers, loading and saving the on-disk cache format, and looking up alternative origins/protocols for later connections.

## Important APIs/Data Structures
- `struct altsvc` and `struct altsvcinfo` from `altsvc.h` are the core cache entry and cache container.
- `Curl_alpnid2str`, `Curl_altsvc_init`, `Curl_altsvc_load`, `Curl_altsvc_save`, `Curl_altsvc_ctrl`, `Curl_altsvc_parse`, `Curl_altsvc_lookup`, and `Curl_altsvc_cleanup` form the public internal API.
- Internal helpers include `altsvc_createid`, `altsvc_add`, `altsvc_load`, `altsvc_out`, `altsvc_flush`, and `hostcompare`.
- The cache is stored as a `Curl_llist`, capped by `MAX_ALTSVC_ENTRIES`.

## Control Flow
Initialization allocates an empty cache and seeds protocol-enable flags based on build features. File loading copies the filename into the cache, opens the file, skips malformed lines, and parses valid records with `altsvc_add`; expired entries are ignored during load. Header parsing handles the `clear` directive, otherwise parses one or more alternatives, optional `ma`/`persist` attributes, flushes prior entries for the same source origin on the first accepted alternative, and appends fresh entries with computed expiry. Lookup walks the list, evicts expired entries opportunistically, and returns the first entry matching source ALPN, host, port, and enabled destination protocol bits.

## Dependencies
- Uses string and parsing helpers from `curlx/strparse.h`.
- Uses `Curl_getdate_capped`, `Curl_get_line`, `curlx_fopen`, and linked-list helpers from other curl internals.
- Depends on `enum alpnid` and `Curl_str2alpnid` from broader HTTP/connection code.
- Optional IPv6 formatting in `altsvc_out` depends on `curlx_inet_pton`.

## Integration Points
- Consumes HTTP response header values through `Curl_altsvc_parse`.
- Persists state across transfers with `Curl_altsvc_load` and `Curl_altsvc_save`.
- `Curl_altsvc_lookup` feeds later connection selection logic by returning candidate alternative destinations and a "same destination" hint.
- `Curl_altsvc_ctrl` lazily attaches an alt-svc cache to `Curl_easy`.

## Risks
- Parsing is intentionally forgiving; malformed alternatives are skipped without surfacing detailed errors, which can hide server-side issues.
- Eviction is simple FIFO-by-list-head once `MAX_ALTSVC_ENTRIES` is reached, not priority-based.
- Cache mutation during lookup means callers must tolerate side effects from expiry cleanup.
- Host normalization is partial: trailing dots and bracketed IPv6 are handled, but broader canonicalization depends on callers.

## Test/Build Signals
- The entire file is gated by `!CURL_DISABLE_HTTP && !CURL_DISABLE_ALTSVC`.
- Debug/unit-test builds override `time()` via `CURL_TIME`, which is a strong signal that expiry and persistence logic is expected to be tested deterministically.
- Save logic uses atomic-tempfile style `Curl_fopen` plus rename, signaling that cache durability matters across runs.
