# Research: sources/cmake/Tests/RunCMake/FindLua/FindLuaTest.cmake

## Purpose
This CMake script encodes a focused RunCMake test case for `FindLua`. It sets up module inputs, calls discovery or build commands, and asserts behavior through fatal errors, target checks, or emitted status output.

## Important APIs/Data Structures
Helper definitions: `require_found`, `require_find`, `test_prefix_path`, `test_include_path`, `test_env_path`, `test_path`. Important CMake commands: `find_package`, `if`, `message`, `foreach`. Key variables: `CMAKE_INCLUDE_PATH`, `CMAKE_PREFIX_PATH`, `CMAKE_FRAMEWORK_PATH`, `CMAKE_SYSTEM_INCLUDE_PATH`, `CMAKE_SYSTEM_PREFIX_PATH`, `CMAKE_SYSTEM_FRAMEWORK_PATH`, `LUA_INCLUDE_DIR`.

## Control Flow
The script is procedural CMake: it sets variables, then performs package discovery, iteration over variants or cases, conditional branching. User-defined helpers such as `require_found`, `require_find`, `test_prefix_path`, `test_include_path`, `test_env_path`, `test_path` encapsulate repeated checks or setup. Validation failures are surfaced directly through fatal or non-fatal diagnostic messages rather than deferred assertions.

## Dependencies
The file depends on `Lua ${VERSION} QUIET`, `same-directory RunCMakeTest.cmake harness`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with `FindLua` search-path and version-selection checks; the generic `RunCMake` test driver; peer fixtures such as `RunCMakeTest.cmake`.

## Risks
Key risks: behavior is sensitive to cache, environment, or generator state; version and policy assertions can become stale when upstream CMake behavior changes; small diagnostic text changes can break golden-output expectations.

## Test/Build Signals
Test and build signals: primary signal is whether package discovery succeeds and which variables/targets are set.
