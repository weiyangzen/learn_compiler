# Research: sources/cmake/Source/cmFileAPICache.cxx

## Purpose
`cmFileAPICache.cxx` implements the file-API dumper for the `cache` object kind. It serializes all current CMake cache entries, including each entry’s type, value, and property list, into the JSON shape expected by the file API.

## Important APIs/data structures
- Free function `cmFileAPICacheDump(cmFileAPI&, unsigned int)`: external entry point used by `cmFileAPI`.
- Internal helper class `Cache` with methods:
  `Dump()`, `DumpEntries()`, `DumpEntry(std::string const&)`, `DumpEntryProperties(std::string const&)`, and `DumpEntryProperty(std::string const&, std::string const&)`.
- `Cache` stores:
  `FileAPI`, `Version`, and `cmState* State`.
- Uses `cmState` APIs such as `GetCacheEntryKeys`, `GetCacheEntryType`, `GetSafeCacheEntryValue`, `GetCacheEntryPropertyList`, and `GetCacheEntryProperty`.

## Control flow
1. `cmFileAPICacheDump` constructs the internal `Cache` helper and returns `Dump()`.
2. The constructor resolves the `cmState` from the `cmake` instance held by `cmFileAPI`.
3. `Dump()` creates the root JSON object and fills its `entries` array.
4. `DumpEntries()` obtains all cache entry names, sorts them for deterministic output, and serializes each with `DumpEntry()`.
5. `DumpEntry()` writes the entry name, canonicalized cache-entry type string, and safe value; it appends a `properties` array only if one is non-empty.
6. `DumpEntryProperties()` and `DumpEntryProperty()` sort property names and serialize each property/value pair.

## Dependencies
- File-API coordinator: `cmFileAPI`.
- Core CMake state: `cmake`, `cmState`, `cmValue`.
- JSON output via `Json::Value`.
- Standard sorting/container utilities.

## Integration points
- Called only through `cmFileAPI::BuildCache`.
- Uses `GetCMakeInstance()` from `cmFileAPI` to access the authoritative cache state at reply-generation time.
- Returns only the object body; `cmFileAPI` adds object-kind/version metadata and writes the file.

## Risks
- `Version` is currently ignored, so schema divergence would require adding explicit branching later.
- The dumper exposes raw cache values and properties, so any sensitive or unstable cache metadata becomes part of the external API surface.
- Sorting provides determinism, but large caches may still make this object expensive to produce if generated frequently.

## Test/build signals
- There are no inline test references in this file, so validation is likely driven through file-API integration tests for the `cache-v2` object kind.
- Deterministic sorting of entries and properties is a strong signal that stable reply diffs matter for external consumers and test baselines.
