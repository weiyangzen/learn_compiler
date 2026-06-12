# Research: sources/cmake/Modules/FindSDL.cmake

## Purpose
`FindSDL.cmake` locates SDL 1.x, not newer SDL2/SDL3 packages. It resolves headers and base libraries, accounts for common platform-specific link requirements such as `SDLmain`, `Cocoa`, `Threads`, or MinGW flags, and exposes a modern imported target `SDL::SDL`.

## Important APIs/data structures
- Policy `CMP0159` is enabled for reliable version-macro extraction.
- `SDL_INCLUDE_DIR`, `SDL_LIBRARY_TEMP`, `SDLMAIN_LIBRARY`, and final `SDL_LIBRARY`/`SDL_LIBRARIES` are the core variables.
- `SDL_BUILDING_LIBRARY` suppresses `SDLmain` linkage when building SDL itself.
- Version outputs are parsed from `SDL_version.h` into `SDL_VERSION_MAJOR`, `SDL_VERSION_MINOR`, `SDL_VERSION_PATCH`, and `SDL_VERSION`.

## Control flow
The module finds the include directory and base library, with a Visual C++ path suffix chosen from pointer size. If the caller is building an application, it optionally finds `SDLmain`. It then adds platform-specific extras: `Threads` on non-Apple systems, `-framework Cocoa` on Apple, and `mingw32 -mwindows` for MinGW. The final link list is cached as `SDL_LIBRARY`, version macros are parsed from `SDL_version.h`, and `find_package_handle_standard_args` plus imported-target creation finish the configuration.

## Dependencies
- Uses `find_path`, `find_library`, `file(STRINGS)`, and `FindPackageHandleStandardArgs`.
- Calls `find_package(Threads)` on non-Apple platforms.
- Depends on environment hint `SDLDIR` and conventional SDL 1.x install layouts.

## Integration points
- Legacy callers can use `SDL_LIBRARY` or `SDL_LIBRARIES`; newer callers can link to `SDL::SDL`.
- The module is the base dependency for other SDL-related finders in this directory, especially `FindSDL_sound.cmake`.
- `SDL_BUILDING_LIBRARY` changes behavior for library producers versus application consumers.

## Risks
- The module targets SDL 1.x conventions, including `SDLmain` assumptions that do not generalize to newer SDL branches.
- Final link ordering is assembled manually and varies by platform, which can expose linker-order issues on uncommon toolchains.
- It assumes `SDL_version.h` is present to derive version information; partial SDK installs may still link but report no version.

## Test/build signals
- Successful header and library discovery plus version-header parsing are the main configuration signals.
- Imported target creation is a useful downstream readiness signal because it requires the basic include and link information to be coherent.
- No compile probe is performed, so transitive link correctness is inferred rather than validated.
