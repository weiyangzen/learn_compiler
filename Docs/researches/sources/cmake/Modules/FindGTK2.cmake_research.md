# Research: sources/cmake/Modules/FindGTK2.cmake

## Purpose
`FindGTK2.cmake` is a large compatibility finder for GTK 2.x and gtkmm-era related libraries. It supports many optional components, version checks, imported targets, and platform-specific path heuristics for older packaging layouts.

## Important APIs/Data Structures
The public surface includes `GTK2_FOUND`, `GTK2_VERSION*`, `GTK2_INCLUDE_DIRS`, `GTK2_LIBRARIES`, `GTK2_TARGETS`, and `GTK2_DEFINITIONS`, plus component-specific `GTK2_<COMPONENT>_*` variables and imported targets such as `GTK2::gtk` and `GTK2::gtkmm`. Core helpers are `_GTK2_GET_VERSION`, `_GTK2_SIGCXX_GET_VERSION`, `_GTK2_FIND_INCLUDE_DIR`, `_GTK2_FIND_LIBRARY`, `_GTK2_ADD_TARGET_DEPENDS`, `_GTK2_ADD_TARGET_INCLUDE_DIRS`, and `_GTK2_ADD_TARGET`. `SelectLibraryConfigurations.cmake` handles debug/release library synthesis.

## Control Flow
The module defaults to the `gtk` component if none is specified. It seeds pkg-config hints, defines a large amount of reusable include/library search logic, then iterates requested components and performs component-specific discovery and imported-target assembly, including transitive dependency declarations between GTK, glib, pango, cairo, atk, sigc++, and gtkmm families. After component discovery it computes the GTK version from `gtkversion.h`, validates each requested component with `find_package_handle_standard_args`, optionally swaps `GTK2_LIBRARIES` to imported targets, and finally either publishes a deduplicated successful aggregate result or clears the public variables on failure.

## Dependencies
Dependencies include `PkgConfig`, `FindPackageHandleStandardArgs`, `SelectLibraryConfigurations.cmake`, and `find_package(Freetype)`-style assumptions embedded in component validation. It also depends heavily on registry keys, environment variables, multiarch paths, and old Unix/macOS/Windows install conventions.

## Integration Points
Projects use `find_package(GTK2 COMPONENTS ...)` and typically link imported targets like `GTK2::gtk` or `GTK2::gtkmm`. The module also supports older list-based consumption through `GTK2_INCLUDE_DIRS`, `GTK2_LIBRARIES`, and `GTK2_DEFINITIONS`.

## Risks
This file contains a high amount of heuristic branching and historical baggage, so regressions are easy when one platform's layout differs from expectations. Component graphs are manually encoded and can drift from real packaging. Some helper functions `FATAL_ERROR` on version-parse anomalies, which turns malformed headers into hard configure failures rather than soft package-not-found behavior.

## Test/Build Signals
Positive signals include component-scoped `GTK2_<COMPONENT>_FOUND`, consistent `GTK2_VERSION`, populated imported targets, and deduplicated global include/library lists. Useful build signals also include `GTK2_DEBUG` trace output, which explains search suffixes and path decisions. Failures typically manifest as component-level FPHSA errors or a final reset of all aggregate outputs.
