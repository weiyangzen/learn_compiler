# Research: sources/cmake/Modules/FindDart.cmake

## Purpose
`FindDart.cmake` is a deprecated finder for the old DART testing software installation root.

## Important APIs/data structures
- Result variable: `Dart_FOUND`.
- Cache variable: `DART_ROOT`.
- Test guard variables: `_FindDart_testing`, `_FindDart_included`.

## Control flow
The module first short-circuits under its internal testing mode. Otherwise it runs `find_path(DART_ROOT README.INSTALL ...)` with environment, project-relative, Windows root, and registry hints, then validates the result using `find_package_handle_standard_args(Dart DEFAULT_MSG DART_ROOT)` and marks `DART_ROOT` advanced.

## Dependencies
- `FindPackageHandleStandardArgs`
- Windows registry lookup for `Dart\\InstallPath`

## Integration points
- Exposes only an installation root; callers are expected to interpret that tree themselves.
- Policy `CMP0145` controls whether the module is available at all in newer CMake behavior.

## Risks
- Discovery hinges on the presence of a `README.INSTALL` sentinel, which is brittle.
- The module is deprecated and intentionally thin; modern consumers should not build new logic on top of it.

## Test/build signals
- `Dart_FOUND` and a populated `DART_ROOT` are the only configured outputs.
- Internal `_FindDart_testing` behavior indicates this module has dedicated self-test hooks in the CMake source tree.
