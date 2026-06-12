# Research: sources/cmake/Modules/FindFLTK.cmake

## Purpose
`FindFLTK.cmake` locates FLTK, preferring FLTK's own CMake configuration when available, and otherwise falls back to legacy executable/header/library probing with support for optional FLUID, forms, images, and OpenGL pieces.

## Important APIs/data structures
- Result variables: `FLTK_FOUND`, `FLTK_LIBRARIES`, `FLTK_WRAP_UI`.
- Hint variables: `FLTK_SKIP_FLUID`, `FLTK_SKIP_FORMS`, `FLTK_SKIP_IMAGES`, `FLTK_SKIP_OPENGL`.
- Cache variables: `FLTK_FLUID_EXECUTABLE`, `FLTK_INCLUDE_DIR`, `FLTK_*_LIBRARY_{RELEASE,DEBUG}`.
- Internal metadata: `FLTK_BUILT_WITH_CMAKE`, `FLTK_CMAKE_PATH`, `FLTK_PLATFORM_DEPENDENT_LIBS`, `FLTK_IMAGES_LIBS`.

## Control flow
The module first resolves OpenGL and platform-dependent companion libraries. It then tries to locate `FLTKConfig.cmake` by scanning paths derived from `PATH` and `ENV{FLTK_DIR}`. If found, it includes the config file, resolves `fluid`, imports cache metadata about optional bundled jpeg/png/zlib pieces, and seeds library names from the config-provided build. If config mode is unavailable, it falls back to finding `fluid`, using its location to search for headers/libraries, optionally querying `fltk-config --cxxflags`, `--libs`, and `--use-images --ldflags`, and using `SelectLibraryConfigurations` to assemble release/debug variants. Finally it concatenates the requested optional libraries, validates required pieces with `find_package_handle_standard_args()`, appends platform libraries in platform-specific order, and publishes several deprecated compatibility variables.

## Dependencies
- `find_package(OpenGL)` when OpenGL support is not skipped
- `FindX11.cmake` on Unix
- `SelectLibraryConfigurations.cmake`
- Optional external `fltk-config`

## Integration points
- Supports both modern FLTK CMake installs and older non-CMake installs.
- Exposes variable-based link information rather than creating imported targets itself; downstream code often wraps it.
- `FLTK_WRAP_UI` indicates whether `fluid`-driven UI code generation can be enabled.

## Risks
- The config-mode path search is bespoke rather than using `find_package(... NO_MODULE)`, so it may diverge from standard package-search semantics.
- Legacy fallback relies on `fltk-config` command parsing and manual library assembly, which is fragile.
- `link_directories()` is called in config-built mode, introducing global linker-search side effects.

## Test/build signals
- `FLTK_FOUND` with `FLTK_INCLUDE_DIR` and `FLTK_LIBRARIES` is the module’s success gate.
- Presence of `FLTK_FLUID_EXECUTABLE` controls whether FLUID-based integration is available unless explicitly skipped.
- Release/debug library variables and `FLTK_IMAGES_LIBS` provide finer-grained signals for packaging correctness.
