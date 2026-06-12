# Research: sources/cmake/Modules/FindPike.cmake

## Purpose
`FindPike.cmake` locates the Pike interpreter/compiler executable and its development header root.

## Important APIs/data structures
- Public entrypoint: `find_package(Pike)`.
- Result variable: `Pike_FOUND`.
- Cache variables: `PIKE_INCLUDE_PATH`, `PIKE_EXECUTABLE`.
- Implicit input: `PIKE_POSSIBLE_INCLUDE_PATHS` if supplied by caller/environment context.

## Control flow
The module searches for `program.h` beneath a few hardcoded Pike include suffixes and searches for several Pike executable names (`pike8.0`, `pike`, `7.8`, `pike7.4`). It marks both results advanced, then sets `Pike_FOUND` manually to true only when both include path and executable are present.

## Dependencies
- No helper modules.
- Uses only `find_path()` and `find_program()`.

## Integration points
- Consumers are expected to use the raw executable and include variables directly.
- Unlike many other find modules in this directory, it does not rely on `FindPackageHandleStandardArgs.cmake`.

## Risks
- The executable name list includes an odd bare `7.8` token, which may be a historical artifact and not a valid executable name on most systems.
- Search coverage is narrow and version-specific.
- No version extraction or imported target support is provided.

## Test/build signals
- Presence of both `PIKE_EXECUTABLE` and `PIKE_INCLUDE_PATH` is the entire success criterion.
- Manual `set(Pike_FOUND TRUE/FALSE)` makes the control path straightforward but less standardized than FPHSA-based modules.
