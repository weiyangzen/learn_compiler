# Research: sources/cmake/Source/CPack/cmCPackGeneratorFactory.cxx

## Purpose
This file implements the registry that decides which CPack generators are available in the current build/runtime environment and constructs them on demand.

## Important APIs/Data Structures
- `cmCPackGeneratorFactory` stores generator constructors in `GeneratorCreators` and human-readable descriptions in `GeneratorDescriptions`.
- The constructor is effectively the availability matrix for CPack generators.
- `NewGenerator()` allocates the selected generator and injects the shared logger.
- `RegisterGenerator()` records a new entry and guards against null factory functions.

## Control Flow
- The constructor conditionally registers archive formats, self-extracting archives, installer generators, and platform-specific generators by calling each class's `CanGenerate()` under build/platform guards.
- `NewGenerator()` looks up the requested name, invokes the stored factory callback, and returns a `std::unique_ptr`.
- `RegisterGenerator()` is a thin insert path used exclusively during factory bootstrap.

## Dependencies
- Depends on many concrete generator headers, plus compile-time feature macros such as `ENABLE_BUILD_FREEBSD_PKG` and `ENABLE_BUILD_WIX_GENERATOR`.
- Uses platform guards for Apple, Cygwin, Linux, Windows exclusions, and Qt IFW/WiX support.
- Uses `cmCPackLog` for registration-time error reporting and logger injection.

## Integration Points
- This is the entry point that connects user-visible generator names like `DEB`, `INNOSETUP`, `External`, `DragNDrop`, and `FREEBSD` to their concrete classes.
- Availability is a joint product of build flags and runtime `CanGenerate()` probes, so the factory mediates both compiled capability and host capability.
- The descriptions map is likely consumed by higher-level code that lists supported generators to users.

## Risks
- The constructor hardcodes the global generator registry, so every new generator requires touching this file.
- Registration order is fixed here; any UI or resolution logic that relies on iteration order inherits `std::map` ordering, not registration ordering.
- A generator with an overly permissive `CanGenerate()` can appear available even when downstream tools are actually missing.

## Test/Build Signals
- Compile-time feature macros are directly visible here, making this file a good signal for whether optional generators were compiled in.
- Runtime behavior is easy to validate by listing `GetGeneratorsList()` or constructing named generators and observing `nullptr` vs instantiated objects.
