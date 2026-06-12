# Research: sources/cmake/Modules/CMakeFindEclipseCDT4.cmake

## Purpose
This helper configures generator-side integration for the Eclipse CDT4 extra generator by locating Eclipse, inferring its version, computing default make arguments, and caching compiler macro/include metadata for IDE consumption. It is focused on generated project usability rather than package discovery.

## Important APIs/data structures
The main local API is `_FIND_ECLIPSE_VERSION()`. Important variables are `CMAKE_ECLIPSE_EXECUTABLE`, `CMAKE_ECLIPSE_VERSION`, `CMAKE_ECLIPSE_MAKE_ARGUMENTS`, `CMAKE_ECLIPSE_GENERATE_LINKED_RESOURCES`, `CMAKE_ECLIPSE_GENERATE_SOURCE_PROJECT`, and the `CMAKE_EXTRA_GENERATOR_*` caches populated by the included macro/include helper.

## Control flow
The module first locates the `eclipse` executable and, if present, tries to determine its version by inspecting naming conventions and version text, defaulting to a minimum known version when exact parsing fails. It then counts processors, seeds `CMAKE_ECLIPSE_MAKE_ARGUMENTS` with `-jN` for Unix `make` workflows, exposes cache toggles controlling linked resources and source-project generation, and includes `CMakeExtraGeneratorDetermineCompilerMacrosAndIncludeDirs.cmake` so the generated Eclipse project contains builtin compiler macros and include paths.

## Dependencies
Dependencies include the external Eclipse executable, `ProcessorCount`, the chosen `CMAKE_MAKE_PROGRAM`, and the extra-generator compiler macro/include helper module. The version-detection logic also depends on Eclipse output conventions that may vary across distributions.

## Integration points
The Eclipse CDT4 generator consumes the discovered version, make arguments, resource toggles, and compiler metadata when writing `.project` and related files. Those settings directly affect how Eclipse invokes builds and how well it can parse project headers and macros.

## Risks
Version detection is best-effort and can silently fall back to a lower-bound assumption, which may hide incompatibilities with newer or repackaged Eclipse variants. Like other IDE helper modules, it also inherits fragility from compiler macro/include parsing and from simplistic parallel-build heuristics.

## Test/build signals
The module emits `STATUS` messages when it finds or approximates the Eclipse version and leaves several Eclipse-specific cache variables behind. Problems usually show up as absent open-project integration, incorrect parallel build flags, or IDE parsing issues if builtin include directories or macros were not captured correctly.
