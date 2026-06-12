# Research: sources/cmake/Modules/FindPackageMessage.cmake

## Purpose
`FindPackageMessage.cmake` provides a tiny utility command used by find modules to print a package-found message only when the result details have changed.

## Important APIs/data structures
- Public command: `find_package_message(pkg msg details)`.
- Cache variable pattern: `FIND_PACKAGE_MESSAGE_DETAILS_<pkg>`.

## Control flow
The function checks `<pkg>_FIND_QUIETLY` and returns silently for quiet package lookups. Otherwise it strips newlines from the `details` key and compares it against a cache entry named `FIND_PACKAGE_MESSAGE_DETAILS_<pkg>`. If the details differ, it strips the message, prints it via `message(STATUS ...)`, and stores the normalized details in the cache to suppress duplicate output on later configure passes.

## Dependencies
- No external module dependencies; it only relies on standard CMake commands and the package-specific quiet variable convention set by `find_package()`.

## Integration points
- `FindPackageHandleStandardArgs.cmake` uses it as the normal success-message backend.
- Custom find modules can call it directly when they need deduplicated status output without reimplementing cache tracking.

## Risks
- Message deduplication keys off the raw `details` string, so callers must provide stable and sufficiently unique detail payloads.
- The cache-based suppression persists across reconfigure runs, which is intended but can obscure repeated diagnostics if `details` is too coarse.

## Test/build signals
- Cache writes to `FIND_PACKAGE_MESSAGE_DETAILS_<pkg>` are the persistence signal.
- Quiet package calls intentionally suppress status output.
- A changed `details` string is the trigger for renewed user-visible output.
