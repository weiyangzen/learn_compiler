# Research: sources/cmake/Modules/FindLua50.cmake

## Purpose
`FindLua50.cmake` is a legacy finder dedicated to the obsolete Lua 5.0 branch. It predates the more capable version-agnostic `FindLua.cmake` and reflects older packaging assumptions, including a separate `lualib` library.

## Important APIs/Data Structures
The key outputs are `Lua50_FOUND`, `LUA_INCLUDE_DIR`, `LUA_LIBRARY_lua`, `LUA_LIBRARY_lualib`, and `LUA_LIBRARIES`. The module also preserves the deprecated all-caps `LUA50_FOUND` compatibility variable through `find_package_handle_standard_args()`.

## Control Flow
The finder searches for `lua.h` using several common include suffixes (`lua50`, `lua5.0`, `lua5`, `lua`) and `LUA_DIR` environment hints. It then looks for the main Lua library under several 5.0-era names. If the located library path is a macOS framework, the module assumes the framework already bundles `lualib` and treats the framework as the whole link interface. Otherwise it separately searches for `lualib`, and if both pieces exist it assembles `LUA_LIBRARIES`, appending `libm` on Unix platforms other than Apple. Final success is decided entirely by the assembled library list and include directory.

## Dependencies
It depends only on `FindPackageHandleStandardArgs.cmake` and standard `find_path()`/`find_library()` behavior.

## Integration Points
Downstream code typically wraps the resulting variables into its own interface target, as shown in the module documentation. Modern code should prefer `FindLua.cmake`, but this file remains relevant when preserving historical build behavior against Lua 5.0 installations.

## Risks
The module does not extract or verify a version string, so it trusts filesystem naming conventions entirely. It also assumes a split `lua` plus `lualib` packaging model that is uncommon in newer distributions. Because it performs no compile or link probe, mismatched headers and libraries can still pass discovery.

## Test/Build Signals
The only real signals are successful discovery of `lua.h` and assembly of a non-empty `LUA_LIBRARIES` list, either as a framework or as `lualib + lua (+ m)` on Unix.
