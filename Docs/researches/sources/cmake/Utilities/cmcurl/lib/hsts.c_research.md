# Research: sources/cmake/Utilities/cmcurl/lib/hsts.c

## Purpose
`hsts.c` implements libcurl's HTTP Strict Transport Security cache. It parses `Strict-Transport-Security` response headers, maintains an in-memory host policy list with expiration and subdomain rules, and synchronizes that cache with files and user callbacks.

## Important APIs/data structures
- `struct hsts`: cache object containing a linked list, persisted filename, and flags.
- `struct stsentry`: one host rule with expiry, `includeSubDomains`, and inline host storage.
- `Curl_hsts_init()` / `Curl_hsts_cleanup()`: cache lifecycle.
- `Curl_hsts_parse(...)`: parses one STS header value for a given hostname and updates/removes cache entries.
- `Curl_hsts(...)`: lookup routine supporting exact and longest-tail subdomain matches while pruning expired entries.
- Persistence APIs:
  - `Curl_hsts_save`
  - `Curl_hsts_loadfile`
  - `Curl_hsts_loadcb`
  - `Curl_hsts_loadfiles`

## Control flow
The runtime update path starts in `Curl_hsts_parse()`. It rejects IP-literal hosts per RFC 6797, tokenizes the directive list, requires a single `max-age`, records optional `includesubdomains`, and ignores unknown directives. `max-age=0` deletes an exact cached entry; otherwise the code converts the relative max-age to an absolute expiry and either updates an existing exact host entry or creates a new one.

Lookup via `Curl_hsts()` simultaneously enforces cache hygiene and policy selection. As it scans the linked list it removes expired entries, returns immediate exact matches, and otherwise keeps the longest eligible subdomain tail match when `includeSubDomains` permits it.

Persistence is dual-mode. `Curl_hsts_save()` can atomically write a file through `Curl_fopen()` temporary storage and can also stream entries to the user `hsts_write` callback. `hsts_load()` reads the documented text format line by line, ignoring comments and malformed records. `hsts_pull()` performs equivalent loading from the `hsts_read` callback using bounded buffers. `Curl_hsts_loadfiles()` iterates configured filenames under the HSTS share lock.

## Dependencies
- Linked-list support from `llist.h`.
- File and line-reading helpers from `curl_fopen.h` and `curl_get_line.h`.
- Date parsing via `parsedate.h`.
- Share locking via `curl_share.h`.
- String parsing helpers in `curlx/strparse.h` and `curlx/strcopy.h`.
- `Curl_host_is_ipnum()` from the resolver layer.

## Integration points
- `http.c` calls `Curl_hsts_parse()` when processing `Strict-Transport-Security` response headers on secure transfers.
- File-based HSTS state survives handle resets because the cache stores its own filename copy.
- Share locks indicate this cache can participate in shared state across easy handles.

## Risks
- The cache uses a simple linked list with a hard cap (`MAX_HSTS_ENTRIES`); once full, oldest entries are evicted FIFO rather than by expiry or specificity.
- Syntax errors in individual file lines are intentionally ignored, which is robust operationally but can hide configuration mistakes.
- Time behavior matters: expiration decisions rely on `time(NULL)` and can differ under debug/test time overrides.

## Test/build signals
- Compiled only when both HTTP and HSTS support are enabled.
- Debug/unit-test builds expose `deltatime` and a `CURL_TIME` environment-based time override, making expiry behavior testable.
- The save/load code paths, callback adapters, and secure-only header parsing in `http.c` are the main integration checkpoints.
