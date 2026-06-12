# Research: sources/cmake/Source/cmGlobVerificationManager.h

## Purpose
Declares the manager that tracks glob expressions during configuration and exposes the protected API used by CMake state machinery and generators to support build-time glob verification.

## Important APIs/data structures
- Protected methods:
  - `SaveVerificationScript(...)`
  - `AddCacheEntry(...)`
  - `GetCacheEntries()`
  - `Reset()`
  - `DoWriteVerifyTarget()`
  - `GetVerifyScript()`
  - `GetVerifyStamp()`
- Internal data structures:
  - `CacheEntryKey`
  - `CacheEntryValue`
  - `using CacheEntryMap = std::map<CacheEntryKey, CacheEntryValue>`
- Friend declaration: `friend class cmState`.

## Control flow
The header shows a deliberately constrained ownership model: normal users of the type do not mutate cache state directly, while `cmState` is explicitly allowed to add cache values. Generators interact mainly through the query methods and the saved script/stamp paths.

## Dependencies
- `cmListFileCache.h` for `cmListFileBacktrace`.
- Standard map/vector/string/utility types.
- Forward declarations for `cmMessenger` and `cmGlobCacheEntry`.

## Integration points
This class is an internal coordination point between configure-time glob collection (`cmState`) and generator backends that may need to emit explicit verification steps. The protected interface suggests it is inherited or embedded into broader state-holding components rather than used as a public standalone utility.

## Risks
- The protected API narrows accidental use, but it also makes the ownership graph less obvious to new maintainers unless they trace the friend relationship.
- `CacheEntryKey` ordering semantics determine cache uniqueness, so any field addition or comparison change affects correctness globally.

## Test/build signals
Build-time signals come from successful integration with `cmState` and generator code. Functional verification depends on the `.cxx` implementation correctly populating and exposing script/stamp paths and cache contents.
