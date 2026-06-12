# Research: sources/cmake/Modules/FindFLTK2.cmake

## Purpose
`FindFLTK2.cmake` locates the abandoned FLTK 2.x branch using a mixture of config-file loading and legacy manual probing, exposing variable-based results tailored to that old API line.

## Important APIs/data structures
- Result variables: `FLTK2_FOUND`, `FLTK2_LIBRARIES`, `FLTK2_WRAP_UI`.
- Cache variables: `FLTK2_FLUID_EXECUTABLE`, `FLTK2_INCLUDE_DIR`, `FLTK2_BASE_LIBRARY`, `FLTK2_GL_LIBRARY`, `FLTK2_IMAGES_LIBRARY`.
- Internal metadata: `FLTK2_BUILT_WITH_CMAKE`, `FLTK2_PLATFORM_DEPENDENT_LIBS`, `FLTK2_IMAGES_LIBS`.

## Control flow
The module establishes platform-dependent companion libraries, seeds `FLTK2_DIR` from `ENV{FLTK2_DIR}` or `FLTK2_INCLUDE_DIR`, then searches for `FLTK2Config.cmake` in paths derived from `PATH`. If found, it includes the config file, resolves `fluid2`, imports extra image-library dependencies from the cache, and sets canonical library names. If not, it falls back to locating `fluid2`, using its path to search for headers and libraries, and on Unix optionally parsing `fltk2-config --use-images --ldflags` to discover extra dependencies. After search, it sets `FLTK2_FOUND` to `1` optimistically and then clears it if any required variable is missing, builds `FLTK2_LIBRARIES` with platform deps, and emits manual fatal/status diagnostics when requiredness is requested.

## Dependencies
- `FindX11.cmake` on Unix
- Optional external `fltk2-config`
- Direct `load_cache()` use for config-built trees

## Integration points
- Strictly for legacy FLTK 2.x consumers; current projects should generally use `FindFLTK`.
- Exposes only variables, not imported targets.

## Risks
- The module predates modern `find_package_handle_standard_args()` usage and manually manages found-state and requiredness.
- It unconditionally sets `FLTK2_FOUND 1` before checking variables, which is easy to misread and brittle.
- Global `link_directories()` is used in config-built mode.

## Test/build signals
- Success means all of `FLTK2_FLUID_EXECUTABLE`, `FLTK2_INCLUDE_DIR`, `FLTK2_BASE_LIBRARY`, `FLTK2_GL_LIBRARY`, and `FLTK2_IMAGES_LIBRARY` are present.
- Status messages identifying missing variables are the primary diagnostics in non-required mode.
