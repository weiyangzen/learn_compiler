# Research: sources/cmake/Modules/FindLua51.cmake

## Purpose
`FindLua51.cmake` is a branch-specific finder for Lua 5.1. It is more modern than `FindLua50.cmake` in that it extracts a version string from headers, but it still predates the generic version-selection logic in `FindLua.cmake`.

## Important APIs/Data Structures
The main variables are `Lua51_FOUND`, `Lua51_VERSION`, `LUA_INCLUDE_DIR`, `LUA_LIBRARY`, `LUA_LIBRARIES`, `LUA_MATH_LIBRARY`, and compatibility aliases such as `LUA51_FOUND` and `LUA_VERSION_STRING`.

## Control Flow
The module searches for `lua.h` in common 5.1-specific include suffixes and for a matching library under `lua51`, `lua5.1`, `lua-5.1`, or plain `lua`. If a library is found, it assembles `LUA_LIBRARIES`, appending `libm` on Unix platforms except Apple, BeOS, and Haiku. If the header exists, it parses `LUA_RELEASE` from `lua.h` and stores the result as both `Lua51_VERSION` and the deprecated `LUA_VERSION_STRING`. `find_package_handle_standard_args()` then decides success based on the include directory, assembled library list, and parsed version.

## Dependencies
It depends on `FindPackageHandleStandardArgs.cmake` and simple header parsing. No external helper modules or compile tests are involved.

## Integration Points
Projects can wrap the discovered variables into an interface target, but the recommended modern path is to use `FindLua.cmake` and request version 5.1 explicitly if needed. This module mainly preserves compatibility with older build scripts that reference `find_package(Lua51)`.

## Risks
The module does not verify that the discovered library and header actually belong to the same Lua installation; it only parses the header version. It also keeps obsolete platform exceptions and search conventions that may not cover modern package layouts. Since Lua 5.1 is itself obsolete, continued maintenance risk is high.

## Test/Build Signals
The main build signals are discovery of a usable `lua.h`, a matching library file, and a parsable `LUA_RELEASE` macro. Those are sufficient for the package to be reported as found.
