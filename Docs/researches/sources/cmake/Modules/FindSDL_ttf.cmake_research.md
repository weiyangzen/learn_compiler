# Research: sources/cmake/Modules/FindSDL_ttf.cmake

## Purpose
`FindSDL_ttf.cmake` locates the SDL_ttf 1.x text-rendering add-on, normalizing both new and legacy variable names around a simple header/library search.

## Important APIs/data structures
- Policy `CMP0159` is enabled.
- Legacy inputs `SDLTTF_INCLUDE_DIR` and `SDLTTF_LIBRARY` are translated into `SDL_TTF_INCLUDE_DIR` and `SDL_TTF_LIBRARY`.
- Main outputs are `SDL_TTF_INCLUDE_DIRS`, `SDL_TTF_LIBRARIES`, and `SDL_ttf_VERSION`.

## Control flow
The module imports old variable names if necessary, searches for `SDL_ttf.h` and the `SDL_ttf` library, parses version macros from the header, aggregates include/library outputs, and then uses `find_package_handle_standard_args` to set the package result. Finally it mirrors outputs into older `SDLTTF_*` compatibility variables.

## Dependencies
- Uses `find_path`, `find_library`, `file(STRINGS)`, and `FindPackageHandleStandardArgs`.
- Consumes `SDLTTFDIR` and `SDLDIR` environment hints.

## Integration points
- Primarily variable-based integration for legacy SDL_ttf consumers.
- Pairs naturally with `FindSDL.cmake` but does not enforce that dependency itself.

## Risks
- No imported target is created in the implementation, so modern target-based consumers still need to wrap results manually.
- The module does not validate FreeType or other transitive dependencies that may matter for some builds.
- Version reporting depends on header presence and may not reflect the exact library binary selected.

## Test/build signals
- Existence of header and library plus version-macro extraction are the only validation steps.
- `find_package_handle_standard_args(SDL_ttf ...)` is the final found/not-found signal.
- No compile or link probe is performed.
