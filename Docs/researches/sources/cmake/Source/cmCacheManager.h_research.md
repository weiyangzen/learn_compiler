# Research: sources/cmake/Source/cmCacheManager.h

## Purpose
Declares `cmCacheManager`, CMake’s cache persistence and mutation API, along with the nested `CacheEntry` type that stores a single cached variable, its type, and arbitrary properties.

## Important APIs/Data Structures
- `class cmCacheManager::CacheEntry` with fields `Value`, `Type`, `Properties`, and `Initialized`.
- Public cache operations: `LoadCache`, `SaveCache`, `DeleteCache`, `PrintCache`, `IsCacheLoaded`.
- Entry access/mutation APIs: `GetCacheEntryValue`, `SetCacheEntryValue`, `GetCacheEntryType`, property getters/setters, `GetCacheEntryKeys`, `AddCacheEntry`, `RemoveCacheEntry`.
- Version queries: `GetCacheMajorVersion`, `GetCacheMinorVersion`.
- Private helpers for serialization and lookup: `GetCacheEntry`, `CleanCMakeFiles`, output helpers, `PersistentProperties`, `ReadPropertyEntry`, `WritePropertyEntries`.
- Main data members: `std::map<std::string, CacheEntry> Cache`, `bool CacheLoaded`, version integers.

## Control Flow
- The header exposes a key/value store abstraction with typed entries and property access layered on top.
- Many public methods are inline shims that look up a `CacheEntry` and delegate to its property/value methods, returning defaults when the key is missing.
- `AddCacheEntry` is overloaded for different value/help string forms and funnels into the main `cmValue`-based overload.

## Dependencies
- `cmPropertyMap` for entry metadata.
- `cmStateTypes` and `cmValue` for cache entry typing and nullable string views.
- Standard containers for the cache map and property lists.
- Forward declaration of `cmMessenger` for save-time diagnostics.

## Integration Points
- Used by configure logic, GUIs, and commands that need to inspect or mutate `CMakeCache.txt` entries.
- Property methods support GUI-oriented metadata such as help strings and advanced/modified flags.
- Version fields expose compatibility information about the CMake version that produced the cache.

## Risks
- Inline accessors silently return fallback defaults when keys are missing, which is convenient but can mask absent-entry mistakes.
- `CacheEntry` allows property mutation of reserved pseudo-properties like `TYPE` and `VALUE`, so callers must use it consistently.
- Lifetime and thread-safety are unmanaged; the class assumes single-process mutation around configure operations.

## Test/Build Signals
- Interface tests should cover missing-entry defaults, property mutation behavior, overloaded `AddCacheEntry` paths, and version field propagation.
- Build coupling is moderate because this header is a core configuration primitive used broadly across CMake.
