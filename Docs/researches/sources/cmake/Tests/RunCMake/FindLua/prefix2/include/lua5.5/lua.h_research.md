# Research: sources/cmake/Tests/RunCMake/FindLua/prefix2/include/lua5.5/lua.h

## Purpose
This header is a fixture input used to satisfy discovery logic during module tests. It carries just enough version or API surface for CMake to identify the dependency and to distinguish one simulated installation from another.

## Important APIs/Data Structures
Important macros/constants: `LUA_VERSION_MAJOR_N`, `LUA_VERSION_MINOR_N`, `LUA_VERSION_RELEASE_N`, `LUA_VERSION_NUM`, `LUA_VERSION_RELEASE_NUM`, `LUA_VERSION`, `LUA_RELEASE`.

## Control Flow
Control flow is not meaningful here; the file acts as static fixture data.

## Dependencies
The file depends on `its enclosing CMake test and compiler toolchain`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with `FindLua` search-path and version-selection checks; peer fixtures such as `FindLuaTest.cmake`.

## Risks
Key risks: headers used only for detection can silently stop matching if version macros or include paths change.

## Test/Build Signals
Test and build signals: presence at the expected include path is itself a detection signal.
