# Research: sources/cmake/Source/cmLocalCommonGenerator.h

## Purpose

This header declares `cmLocalCommonGenerator`, a shared local-generator base class that factors out behavior common to Makefile-like and Ninja-like generators.

## Important APIs and Data Structures

- `class cmLocalCommonGenerator : public cmLocalGenerator`
  - Adds a cached `std::vector<std::string> ConfigNames` member.
- Public methods:
  - constructor and virtual destructor
  - `GetConfigNames()`
  - `GetWorkingDirectory()`
  - `GetTargetFortranFlags(...)` override
  - `ComputeLongTargetDirectory(...)`
  - `GetTargetDirectory(...)` override
  - `ComputeObjectFilenames(...)` override
- Declares `friend class cmCommonTargetGenerator`, indicating close collaboration with another generator helper.

## Control Flow

1. Derived generators construct this base with a global generator and makefile.
2. Backend-specific code can query `GetConfigNames()` to iterate effective build configurations.
3. Virtual overrides let the base supply common path and flag behavior while still allowing concrete generators to override narrower pieces when necessary.

## Dependencies

- Inherits from `cmLocalGenerator`, so its contract extends the core local-generation interface.
- Forward-declares `cmGeneratorTarget`, `cmGlobalGenerator`, and `cmMakefile` to keep the header compact.
- Uses `std::map`, `std::vector`, `std::string`, and `cmObjectLocations`/`cmSourceFile` via the inherited override signature.

## Integration Points

- Implemented in `cmLocalCommonGenerator.cxx`.
- Serves as the direct base of `cmLocalFastbuildGenerator` in this file set.
- Its overrides define the common backend expectations for object naming and Fortran flag generation consumed by concrete target generators.

## Risks

- Because it sits between `cmLocalGenerator` and concrete backends, interface changes here can force broad downstream refactors.
- The protected `ConfigNames` cache can become stale if lifecycle assumptions about generator configuration discovery change.

## Test and Build Signals

- Build success of concrete derived generators is the immediate signal that the override signatures remain compatible with `cmLocalGenerator`.
- Runtime tests for backend iteration across configurations and object-directory naming indirectly validate this header’s interface.
