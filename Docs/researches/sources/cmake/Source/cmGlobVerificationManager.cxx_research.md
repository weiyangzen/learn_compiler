# Research: sources/cmake/Source/cmGlobVerificationManager.cxx

## Purpose
Implements the state and script generation that back CMake’s glob verification feature. It records glob expressions encountered during configuration, detects inconsistent results within a single configure run, and writes a `VerifyGlobs.cmake` script plus stamp file that generators can hook into build-time regeneration checks.

## Important APIs/data structures
- `SaveVerificationScript(path, messenger)`: materializes the verification script and stamp file under `path/CMakeFiles`.
- `AddCacheEntry(entry, variable, backtrace, messenger)`: inserts or validates one cached glob result.
- `GetCacheEntries()`: rehydrates the internal cache map into `cmGlobCacheEntry` values.
- `Reset()`, `DoWriteVerifyTarget()`, `GetVerifyScript()`, `GetVerifyStamp()`.
- Internal `CacheEntryKey`: compares glob identity using recurse/list-directories/follow-symlinks/relative/expression fields and can reprint the equivalent `file(GLOB...)` command text.
- Internal `CacheEntryValue`: stores initialization state, matched files, and backtrace metadata for all sites that referenced the same glob expression.

## Control flow
`AddCacheEntry()` builds a `CacheEntryKey` from a `cmGlobCacheEntry` and looks it up in the cache map. The first insertion captures the file list and originating backtrace. Repeated identical glob calls append additional backtrace records. If the same logical glob expression produces a different file list later in the same configuration run, the function constructs a fatal diagnostic showing the original and current call sites, then reports it through `cmMessenger`.

`SaveVerificationScript()` exits early when the cache is empty. Otherwise it creates `CMakeFiles/VerifyGlobs.cmake` and `CMakeFiles/cmake.verify_globs`, writes a generated-file banner, and for each initialized cache entry emits:
- backtrace comments for every matching glob invocation,
- a reconstructed `file(GLOB...)` or `file(GLOB_RECURSE...)` command into `NEW_GLOB`,
- the previously observed file list into `OLD_GLOB`,
- mismatch logic that prints added/removed files and touches the stamp file.

After the script is written, it creates the stamp file, stores both output paths on the manager, and returns success.

## Dependencies
- File and path utilities: `cmGeneratedFileStream`, `cmsys::ofstream`, `cmSystemTools`.
- Diagnostics: `cmMessenger`, `cmMessageType`, `cmListFileBacktrace`.
- String helpers: `cmStringAlgorithms`, `cmVersion`.
- Cached input model: `cmGlobCacheEntry`.

## Integration points
- `cmState` is declared as a friend in the header and is the intended producer of cache entries.
- Global generators can query `DoWriteVerifyTarget()`, `GetVerifyScript()`, `GetVerifyStamp()`, and `GetCacheEntries()` to hook verification into generated build graphs.
- `cmGlobalFastbuildGenerator::AddGlobCheckExec()` explicitly consumes the saved script, stamp, and cache entries.

## Risks
- Cache identity is tied to argument fields and exact file-list ordering; changes in glob result ordering could trigger false mismatches.
- The script generation path relies on successful directory creation and file I/O in `CMakeFiles`.
- The same configure-run drift detection is fatal, which is correct for consistency but can surprise workflows that mutate source trees during configuration.
- `PrintGlobCommand()` must stay semantically aligned with how original glob commands are parsed, or diagnostics and verification scripts become misleading.

## Test/build signals
The implementation embeds clear expected signals: a non-empty cache should produce `VerifyGlobs.cmake` and `cmake.verify_globs`; mismatches should print added/removed files and touch the stamp; repeated identical globs should coalesce; and changed results during one configure run should raise a fatal error with backtraces.
