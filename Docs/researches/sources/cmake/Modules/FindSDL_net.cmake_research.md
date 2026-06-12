# Research: sources/cmake/Modules/FindSDL_net.cmake

## Purpose
`FindSDL_net.cmake` resolves the SDL_net 1.x add-on library and its headers, preserving preexisting variable conventions while reporting a normalized package result.

## Important APIs/data structures
- Policy `CMP0159` is enabled for header regex parsing.
- Old names `SDLNET_INCLUDE_DIR` and `SDLNET_LIBRARY` are mapped to canonical cache variables.
- `SDL_NET_INCLUDE_DIRS`, `SDL_NET_LIBRARIES`, and `SDL_net_VERSION` are the main outputs.

## Control flow
The module upgrades old cache names if present, searches for `SDL_net.h` and `SDL_net`, parses version macros from the header, aggregates include and library outputs, runs `find_package_handle_standard_args`, and mirrors final values back into older `SDLNET_*` compatibility variables.

## Dependencies
- Uses `find_path`, `find_library`, `file(STRINGS)`, and `FindPackageHandleStandardArgs`.
- Consumes `SDLNETDIR` and `SDLDIR`.

## Integration points
- Designed for variable-based downstream use and legacy projects.
- Naturally accompanies `FindSDL.cmake`, but the code does not declare a hard dependency on it.

## Risks
- The module assumes classic SDL_net naming and layout; it does not address SDL2_net or SDL3_net conventions.
- No ABI or transitive dependency validation is performed.
- Header-derived version information can be absent or stale relative to the located binary.

## Test/build signals
- The package is considered found only when both include and library outputs resolve.
- Version parsing from `SDL_net.h` provides a secondary consistency signal.
- There is no explicit compile, symbol, or runtime verification.
