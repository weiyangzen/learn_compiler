# Research: sources/cmake/Modules/FindSDL_sound.cmake

## Purpose
`FindSDL_sound.cmake` is the most complex SDL-family finder in this set. It locates SDL_sound 1.x and tries to infer which optional codec libraries must be linked in addition to `SDL_sound` itself by compiling a generated test program and parsing link failures.

## Important APIs/data structures
- Policy `CMP0159` is enabled for version-header parsing.
- `SDL_SOUND_INCLUDE_DIR`, `SDL_SOUND_LIBRARY`, and final `SDL_SOUND_LIBRARIES` are the core outputs.
- `SDL_SOUND_EXTRAS` is a user cache variable that prepends arbitrary extra link flags.
- Optional dependency outputs include `MIKMOD_LIBRARY`, `MODPLUG_LIBRARY`, `OGG_LIBRARY`, `VORBIS_LIBRARY`, `SMPEG_LIBRARY`, `FLAC_LIBRARY`, and `SPEEX_LIBRARY`.
- Temporary files `DetermineSoundLibs.c` and `CMakeLists.txt` are written into `${PROJECT_BINARY_DIR}/CMakeTmp`.

## Control flow
The module first locates headers and the base SDL_sound library. If `SDL_FOUND`, headers, and library are all present, it writes a small test source and temporary `CMakeLists.txt` that link SDL_sound with the already-found SDL package. It runs `try_compile`; on success, `SDL_SOUND_LIBRARIES` is simply the base library plus user extras. On failure, it scans the linker output for symbol prefixes such as `MikMod_`, `ov_`, `SMPEG_`, `FLAC_`, or `speex_`, conditionally locates matching dependency libraries, appends them, and only then sets the final link list. Version macros are parsed from `SDL_sound.h`, and `find_package_handle_standard_args` finalizes the package.

## Dependencies
- Hard logical dependency on `FindSDL.cmake`; the module explicitly expects `SDL_FOUND` and `SDL_LIBRARY`.
- Uses `file(WRITE)`, `try_compile`, `find_library`, `file(STRINGS)`, and `FindPackageHandleStandardArgs`.
- Consumes multiple environment hints for optional codec libraries.

## Integration points
- Downstream projects consume `SDL_SOUND_LIBRARIES` because it may include required transitive codec libraries, not just `SDL_SOUND_LIBRARY`.
- The module documentation recommends composing an imported target that also links transitively against `SDL::SDL`.
- Relies on the current project’s binary directory and CMake test machinery, so it integrates closely with configuration-time build checks.

## Risks
- Link-dependency inference is heuristic: it depends on linker error text containing known symbol prefixes.
- The module writes temporary source/build files into the project binary tree, which can be problematic in constrained or read-only configure environments.
- If the first link failure masks later missing dependencies, the inferred library set may still be incomplete.
- It assumes SDL was already found; otherwise it silently cannot perform its main validation path.

## Test/build signals
- `try_compile` is the central build-readiness signal and makes this module stronger than simple header/library existence checks.
- Parsed linker output is treated as a diagnostic API for missing codec dependencies.
- Version macros in `SDL_sound.h` provide an additional package-identity signal.
