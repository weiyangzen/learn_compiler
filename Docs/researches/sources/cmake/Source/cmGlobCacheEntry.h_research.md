# Research: sources/cmake/Source/cmGlobCacheEntry.h

## Purpose
Defines the value object used to snapshot one `file(GLOB ...)` or `file(GLOB_RECURSE ...)` result set for later verification and reuse.

## Important APIs/data structures
- `struct cmGlobCacheEntry`
  - `bool Recurse`
  - `bool ListDirectories`
  - `bool FollowSymlinks`
  - `std::string Relative`
  - `std::string Expression`
  - `std::vector<std::string> Files`
- Constructor takes all fields and moves the string/vector payloads into place.

## Control flow
There is no runtime logic beyond the constructor. The type acts as a transport object between glob collection code, `cmGlobVerificationManager`, and any generator/runtime consumer that needs a stable snapshot of glob inputs and outputs.

## Dependencies
- Standard strings and vectors.
- `cmConfigure.h` for build configuration.

## Integration points
`cmGlobVerificationManager` accepts `cmGlobCacheEntry` instances when caching glob results and returns them again through `GetCacheEntries()`. The FASTBuild generator also consumes returned entries to build glob-check execution nodes.

## Risks
- The struct is intentionally passive and carries no normalization or validation logic; all correctness depends on callers populating consistent fields.
- Because `Files` preserves ordering, upstream glob ordering changes can affect cache comparison behavior.

## Test/build signals
The type is compile-time plumbing. Runtime validation appears indirectly where cache comparisons or generated verification scripts depend on these fields remaining stable and complete.
