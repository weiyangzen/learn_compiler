# Research: sources/cmake/Modules/FindSDL_gfx.cmake

## Purpose
`FindSDL_gfx.cmake` locates the SDL_gfx 1.x add-on library and exposes either raw include/library variables or an `SDL::SDL_gfx` imported target.

## Important APIs/data structures
- Policy `CMP0159` is enabled for regex-based header parsing.
- `SDL_GFX_INCLUDE_DIRS` and `SDL_GFX_LIBRARIES` are both cache inputs and final outputs.
- Version information is parsed from `SDL_gfxPrimitives.h` into `SDL_gfx_VERSION`.

## Control flow
The module finds headers by checking for multiple SDL_gfx-related header names, chooses a platform-specific library suffix path based on pointer size, finds `SDL_gfx`, and if headers are present parses three version macros. It then finalizes with `find_package_handle_standard_args` and creates `SDL::SDL_gfx` if the package was found.

## Dependencies
- Uses `find_path`, `find_library`, `file(STRINGS)`, and `FindPackageHandleStandardArgs`.
- Consumes `SDLGFXDIR` and `SDLDIR` as install-prefix hints.

## Integration points
- Main integration surface is `SDL::SDL_gfx`.
- The module naturally complements `FindSDL.cmake`, though it does not explicitly require that SDL itself be found first.

## Risks
- The module does not validate ABI compatibility with the separately discovered SDL base library.
- It depends on version macros in a particular header; alternate packaging that omits those headers will reduce observability.
- Variable naming is a mix of old uppercase cache names and new camel-case result names, which can confuse consumers.

## Test/build signals
- Presence of both the library and required headers is the decisive signal.
- Parsed version macros provide an additional sanity check that the located headers are SDL_gfx and not an unrelated install.
- No compile/link probe is performed.
