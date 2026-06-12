# Research: sources/cmake/Source/cmCxxModuleMapper.h

## Purpose
Declares the data structures and functions that map scanned C++ module information to compiler-facing module-map files. It also models BMI discovery and transitive usage state.

## Important APIs/Data Structures
`CxxBmiLocation` encodes unknown/private/known BMI states. `CxxModuleLocations` bundles path conversion and BMI lookup callbacks, `CxxModuleReference` records where a module came from, and `CxxModuleUsage` stores both transitive usage sets and concrete references; the public functions expose map extension selection, usage seeding, content generation, and open-mode selection.

## Control Flow
Callers prepare lookup callbacks and scan results, call `CxxModuleUsageSeed` to populate shared usage state, then ask `CxxModuleMapContent` for a compiler-specific map body. `CxxModuleMapOpenMode` tells writers whether the file format should be opened in text or binary mode.

## Dependencies
Uses `cm::optional`, `cmext::string_view`, STL maps/sets/vectors, and forward declarations for scan-dependency structures. The header keeps toolchain-specific logic abstracted behind enums and callbacks.

## Integration Points
This API is consumed by module-aware generators and build graph code that already has scan results. It forms the contract between scan output, BMI location policy, and file emission.

## Risks
The callback-heavy design gives flexibility but makes correctness depend on caller-supplied path and lookup behavior. The distinction between private and unknown BMI locations is also semantically important for diagnostics and access control.

## Test/Build Signals
Public enum and function contracts here are exercised by integration tests around module scanning and map emission. Compiler support changes would likely require header and implementation updates together.
