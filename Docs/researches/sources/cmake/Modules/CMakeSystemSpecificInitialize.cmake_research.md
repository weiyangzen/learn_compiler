# Research: sources/cmake/Modules/CMakeSystemSpecificInitialize.cmake

## Purpose
- Performs the earliest target-platform reset and initialization step before compiler detection, ensuring host-derived platform booleans do not leak into target testing.

## Important APIs/Data Structures
- Clears legacy platform booleans such as `APPLE`, `UNIX`, `CYGWIN`, `MSYS`, `WIN32`, `BSD`, `LINUX`, and `AIX`.
- Establishes `CMAKE_EFFECTIVE_SYSTEM_NAME`, which can differ from `CMAKE_SYSTEM_NAME` to share compiler/platform fragments across related targets.
- Sets `CMAKE_SYSTEM_SPECIFIC_INITIALIZE_LOADED` as its completion marker.

## Control Flow
- The module unsets platform booleans, assigns `CMAKE_EFFECTIVE_SYSTEM_NAME` from `CMAKE_SYSTEM_NAME`, then includes `Platform/${CMAKE_SYSTEM_NAME}-Initialize` if it exists.
- Platform initialize files may override `CMAKE_EFFECTIVE_SYSTEM_NAME`; Apple-family targets are the documented motivating example.

## Dependencies
- Depends on `CMAKE_SYSTEM_NAME` and optional per-platform initialize fragments.

## Integration Points
- Runs during language enablement before compiler determination, so downstream compiler-info includes rely on the possibly overridden `CMAKE_EFFECTIVE_SYSTEM_NAME`.

## Risks
- Custom platform files that assume old host-side booleans remain set will break, because this module intentionally resets them.
- Misconfigured `-Initialize` fragments can redirect later compiler/platform includes to the wrong effective system namespace.

## Test/Build Signals
- The visible outputs are the reset platform booleans, the final `CMAKE_EFFECTIVE_SYSTEM_NAME`, and the loaded sentinel.
- Problems usually emerge later as missing `Platform/<effective>-<compiler>-<lang>.cmake` includes.
