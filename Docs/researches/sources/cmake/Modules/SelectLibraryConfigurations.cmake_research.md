# Research: sources/cmake/Modules/SelectLibraryConfigurations.cmake

## Purpose
- Normalizes debug and release library discoveries into the conventional `<Pkg>_LIBRARY` and `<Pkg>_LIBRARIES` results expected by classic `Find*.cmake` modules.

## Important APIs/Data Structures
- Defined macros/functions: `macro(select_library_configurations)`.
- Important variables touched: `${basename}_LIBRARY_RELEASE`, `${basename}_LIBRARY_DEBUG`.

## Control Flow
- The `select_library_configurations` macro normalizes cache inputs in three phases: ensure debug/release cache variables exist, compute the effective link item list based on generator configuration support and available variants, then publish `<basename>_LIBRARY`, `<basename>_LIBRARIES`, and optionally `<basename>_FOUND`.

## Dependencies
- Listed-module dependencies: `sources/cmake/Modules/SelectLibraryConfigurations.cmake`. Additional referenced modules not in this work item: `FindPackageHandleStandardArgs`.
- Package lookups: `<PackageName>`, `Foo`.
- Library probes: `Foo_LIBRARY_RELEASE`, `Foo_LIBRARY_DEBUG`.

## Integration Points
- The macro plugs into classic `Find<Package>.cmake` modules between `find_library(...)` discovery and `find_package_handle_standard_args(...)` validation so package result variables reflect multi-config library layouts.
- Notable state handoff variables: `CMAKE_BUILD_TYPE`.

## Risks
- The macro assumes the package exposes debug and release variants in the classic naming pattern. Imported-target-based packages bypass this layer entirely, so mismatches here can produce misleading `_FOUND` results or incorrect link item ordering.

## Test/Build Signals
- Success is reflected in correctly populated `<basename>_LIBRARY`, `<basename>_LIBRARIES`, and optionally `<basename>_FOUND` variables during package discovery. Misconfiguration usually surfaces later as link failures or false negative package detection.
