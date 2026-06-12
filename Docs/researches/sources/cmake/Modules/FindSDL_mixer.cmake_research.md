# Research: sources/cmake/Modules/FindSDL_mixer.cmake

## Purpose
`FindSDL_mixer.cmake` locates the SDL_mixer 1.x library, preserving legacy variable names while exporting normalized include, library, and version results.

## Important APIs/data structures
- Policy `CMP0159` is enabled for version-header parsing.
- Legacy inputs `SDLMIXER_INCLUDE_DIR` and `SDLMIXER_LIBRARY` are upgraded into canonical variables.
- `SDL_MIXER_INCLUDE_DIRS`, `SDL_MIXER_LIBRARIES`, and `SDL_mixer_VERSION` are the downstream-facing results.

## Control flow
The module imports old cache names if needed, finds `SDL_mixer.h` and the `SDL_mixer` library using SDL-specific hints, parses version macros from the header when available, sets aggregate include/library outputs, and finalizes with `find_package_handle_standard_args`. It then backfills older `SDLMIXER_*` compatibility variables.

## Dependencies
- Uses `find_path`, `find_library`, `file(STRINGS)`, and `FindPackageHandleStandardArgs`.
- Consumes `SDLMIXERDIR` and `SDLDIR`.

## Integration points
- Intended for projects that still integrate via variables rather than upstream SDL2/SDL3 package configs.
- Complements `FindSDL.cmake`, though it does not require it explicitly.

## Risks
- The module does not probe transitive codec dependencies; it assumes the single located library is sufficient.
- Compatibility-variable support can conceal mismatches between old and new variable names in downstream code.
- Version extraction depends on header availability, not the actual binary metadata.

## Test/build signals
- Header/library discovery and version macro parsing are the effective validation steps.
- `find_package_handle_standard_args` turns those results into `SDL_mixer_FOUND`.
- There is no compile-time or link-time verification.
