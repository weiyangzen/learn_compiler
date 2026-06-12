# Research: sources/cmake/Source/cmCacheManager.cxx

## Purpose
Implements loading, saving, printing, and deleting of `CMakeCache.txt`, along with per-entry property handling. This file is the concrete persistence layer for CMake cache state.

## Important APIs/Data Structures
- Top-level operations: `LoadCache`, `SaveCache`, `DeleteCache`, `PrintCache`, `AddCacheEntry`, `RemoveCacheEntry`, `GetInitializedCacheValue`.
- Internal serialization helpers: `OutputKey`, `OutputValue`, `OutputValueNoNewlines`, `OutputHelpString`, `OutputWarningComment`, `OutputNewlineTruncationWarning`.
- Property helpers: `PersistentProperties`, `ReadPropertyEntry`, `WritePropertyEntries`.
- `cmCacheManager::CacheEntry` mutators: `SetValue`, `GetPropertyList`, `GetProperty`, `GetPropertyAsBool`, `SetProperty`, `RemoveProperty`, `AppendProperty`.
- Primary store: `std::map<std::string, CacheEntry> Cache`.

## Control Flow
- `LoadCache` opens `<path>/CMakeCache.txt`, optionally clears existing cache state for internal loads, and deletes stale `CMakeFiles/*.cmake` if the cache is absent.
- It parses comment/help text lines, then uses `cmState::ParseCacheEntry` for `key:type=value` entries. Matching property pseudo-entries like `<key>-ADVANCED` are diverted through `ReadPropertyEntry`; normal entries are inserted or overwritten in `Cache`.
- External cache import mode rewrites loaded entries to `INTERNAL` type and rewrites their help strings to warn against editing.
- After parsing, version entries are extracted or synthesized, and internal loads validate that `CMAKE_CACHEFILE_DIR` still points at the same path to catch moved build trees.
- `SaveCache` rewrites version fields and `CMAKE_CACHEFILE_DIR`, emits a standard explanatory header, writes non-internal entries first, then internal entries plus serialized persistent property pseudo-entries, truncating newline-containing values and optionally issuing warnings through `cmMessenger`.
- `DeleteCache` removes `CMakeCache.txt` and the `CMakeFiles` directory.
- `AddCacheEntry` normalizes `PATH`/`FILEPATH` values to Unix slashes, including semicolon-separated lists, then ensures a `HELPSTRING` property exists.

## Dependencies
- `cmState` for cache entry parsing and type conversion.
- `cmMessenger` and `MessageType` for warnings during save.
- `cmGeneratedFileStream` for copy-if-different writes.
- `cmSystemTools`, `cmsys::Glob`, `cmsys::ifstream/ofstream`, `cmVersion`, `cmList`, `cmStringAlgorithms`.

## Integration Points
- Called by higher-level configure flows that need to read and persist CMake cache state.
- Interacts with GUI/CLI property semantics through persistent properties such as `ADVANCED`, `MODIFIED`, and `STRINGS`.
- Writes `CMakeFiles/cmake.check_cache`, which is used by dependency checking logic.

## Risks
- Newlines in values are truncated on save, which is explicitly warned about but still lossy.
- External cache import rewrites entry types and help strings; misuse can obscure original semantics.
- Moved-build-tree detection depends on path normalization and `SameFile`, which can be platform-sensitive.
- Property pseudo-entry naming is string-based; adding new persistent properties requires coordinated serialization/deserialization changes.

## Test/Build Signals
- Core regression targets include round-trip save/load, help-string parsing across multiple `//` lines, property entry handling, newline truncation warnings, path normalization for path lists, and moved-cache diagnostics.
- Build signals are straightforward; failures here would surface as cache corruption, unexpected rebuilds, or GUI property regressions rather than compile-time issues.
