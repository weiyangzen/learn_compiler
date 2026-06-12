# Research: sources/cmake/Utilities/cmcurl/lib/hsts.h

## Purpose
`hsts.h` is the internal interface for libcurl's HSTS cache. It defines the cache and entry layouts, exposes parse/lookup/load/save APIs, and provides compile-time stubs for builds without HSTS or HTTP support.

## Important APIs/data structures
- `MAX_HSTS_ENTRIES`: hard cap for in-memory entries.
- `struct stsentry`: intrusive list node with:
  - `expires`
  - `includeSubDomains`
  - inline `host`
- `struct hsts`: cache object with the entry list, persisted filename, and flags.
- Entry points:
  - `Curl_hsts_init`
  - `Curl_hsts_cleanup`
  - `Curl_hsts_parse`
  - `Curl_hsts`
  - `Curl_hsts_save`
  - `Curl_hsts_loadfile`
  - `Curl_hsts_loadcb`
  - `Curl_hsts_loadfiles`

## Control flow
The API implies three main flows:
1. Create/cleanup the cache object.
2. Update or query it from live HTTP traffic using `Curl_hsts_parse()` and `Curl_hsts()`.
3. Synchronize it with application-managed persistence using files or callbacks.

As with other libcurl optional subsystems, the disabled-build branch is part of the contract. Cleanup becomes a no-op and load/save helpers return success-like values, allowing callers to remain unconditional while the feature is compiled out.

## Dependencies
- `curl_setup.h` for build flags and core types.
- `llist.h` when HSTS is enabled.
- Debug and unit-test builds expose `extern time_t deltatime` for time-shifted testing.

## Integration points
- Included by `hsts.c` and by HTTP response parsing code that consumes STS headers.
- `struct stsentry` is tailored for linked-list storage and hostname tail matching.
- Load/save APIs line up with easy-handle callbacks and file-list configuration managed elsewhere.

## Risks
- The header exposes internal layouts directly, so list semantics and inline-host storage are part of the internal ABI between `hsts.c` and its callers.
- The stubbed disabled-build macros can mask feature absence unless callers know to inspect build configuration.
- `MAX_HSTS_ENTRIES` is a fixed limit with operational consequences under large caches.

## Test/build signals
- `!CURL_DISABLE_HTTP && !CURL_DISABLE_HSTS` is the primary build gate.
- `DEBUGBUILD` or `UNITTESTS` export the time-offset variable used by the implementation's time override.
- The presence of callback-oriented APIs signals that integration tests should cover both file and callback persistence paths.
