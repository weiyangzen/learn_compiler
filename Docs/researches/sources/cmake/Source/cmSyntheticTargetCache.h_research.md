# Research: sources/cmake/Source/cmSyntheticTargetCache.h

## Purpose
`cmSyntheticTargetCache.h` declares a tiny cache structure used to memoize synthetic target lookups. In this subset, it currently tracks C++ module-related synthetic targets by string key.

## Important APIs/Data Structures
- `struct cmSyntheticTargetCache`
  - `std::map<std::string, cmGeneratorTarget const*> CxxModuleTargets;`
- Forward declaration of `cmGeneratorTarget` avoids depending on the full target definition in this header.

## Control Flow
- The header contains no executable logic.
- The exposed structure suggests a simple usage pattern:
  - fill the map during generator-side discovery,
  - reuse cached `cmGeneratorTarget` pointers for repeated synthetic-target resolution.

## Dependencies
- `<map>` and `<string>` from the standard library.
- Forward declaration of `cmGeneratorTarget`.
- `cmConfigure.h` for common build configuration.

## Integration Points
- Lives on the generator side of CMake, where `cmGeneratorTarget` pointers are meaningful and stable enough to cache for a phase of generation.
- The `CxxModuleTargets` name indicates the cache is specifically meant to accelerate or centralize synthetic targets associated with C++ modules.
- Because the cache stores raw pointers, it depends on external ownership and lifetime management by surrounding generator infrastructure.

## Risks
- Raw pointer values in a cache create lifetime and invalidation risk if generator targets are destroyed or rebuilt while the cache persists.
- The `std::map` key space is unconstrained in the type system; key collisions or inconsistent normalization would silently overwrite entries.
- The struct is intentionally open and unspecialized, so any future extension risks ad hoc growth without explicit invariants.

## Test/Build Signals
- This header is data-only and should compile cleanly with minimal dependencies.
- The forward declaration and narrow field set are strong signals that compile-time coupling was intentionally minimized.
- Runtime validation for this type would need to come from higher-level generator tests, especially around cache population and pointer lifetime safety.
