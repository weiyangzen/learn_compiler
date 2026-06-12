# Research: sources/cmake/Modules/FindLua.cmake

## Purpose
`FindLua.cmake` is the version-agnostic Lua finder. Its design centers on discovering an acceptable header first, validating the actual Lua version from the header contents, and then selecting a matching library name strategy.

## Important APIs/Data Structures
The module exports `Lua_FOUND`, `Lua_VERSION`, `Lua_VERSION_MAJOR`, `Lua_VERSION_MINOR`, `Lua_VERSION_PATCH`, `LUA_INCLUDE_DIR`, `LUA_LIBRARY`, `LUA_LIBRARIES`, and compatibility variables such as `LUA_VERSION_STRING`. Its internal structure is function-heavy: `_lua_get_versions()` determines candidate version branches, `_lua_set_version_vars()` builds include suffix lists, `_lua_get_header_version()` parses `lua.h`, and `_lua_find_header()` loops until it finds a version-acceptable header. `LUA_Debug` enables verbose tracing.

## Control Flow
After enabling policies, the module computes the version set to consider based on `Lua_FIND_VERSION` and `Lua_FIND_VERSION_EXACT`. It supports only the Lua 5.x family and orders candidates from newest to oldest. `_lua_find_header()` then iteratively searches likely include suffixes such as `lua54`, `lua5.4`, and `lua-5.4`, parses `lua.h`, and rejects mismatched versions by appending the candidate directory to `CMAKE_IGNORE_PATH` before retrying. Once a suitable header is accepted, the module derives version-specific library basenames, finds the library, and appends `libm` on Unix plus `CMAKE_DL_LIBS` when the Lua library is static. `find_package_handle_standard_args()` finally validates the include and link set.

## Dependencies
It depends on `FindPackageHandleStandardArgs.cmake` and uses standard CMake file parsing, path search, and `CMAKE_DL_LIBS`. No external helper module is required.

## Integration Points
This finder is the recommended replacement for the branch-specific `FindLua50` and `FindLua51` modules. Its header-first matching strategy is particularly important for projects that care about an exact Lua minor version rather than whichever library name happens to be first on disk.

## Risks
The implementation is intentionally limited to Lua major version 5, so a future major branch would require code changes rather than just data updates. Library-name heuristics may still miss nonstandard packaging. The module validates version compatibility using headers but does not compile or link a test program against the selected library.

## Test/Build Signals
The strongest signals are successful parsing of `lua.h` into a version that satisfies the request and subsequent discovery of a correspondingly named library. The iterative header rejection loop is the key guard against silently accepting the wrong Lua branch.
