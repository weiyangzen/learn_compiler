# Research: sources/cmake/Modules/CMakeRCInformation.cmake

## Purpose
- Establishes compile-rule metadata for the Windows resource compiler language (`RC`) after a specific compiler executable has been selected.

## Important APIs/Data Structures
- Key outputs are `CMAKE_SYSTEM_AND_RC_COMPILER_INFO_FILE`, `CMAKE_RC_FLAGS_INIT`, `CMAKE_RC_FLAG_REGEX`, `CMAKE_INCLUDE_FLAG_RC`, `CMAKE_RC_COMPILE_OBJECT`, `CMAKE_RC_USE_LINKER_INFORMATION`, and the loaded sentinel `CMAKE_RC_INFORMATION_LOADED`.
- `CMAKE_BASE_NAME` is derived from the resource compiler executable and drives selection of an optional platform/compiler override file.

## Control Flow
- The module derives a base compiler name, with special handling for `windres`, then includes `Platform/${CMAKE_SYSTEM_NAME}-${CMAKE_BASE_NAME}.cmake` if present.
- It honors `CMAKE_USER_MAKE_RULES_OVERRIDE`, preserving the resolved file path so `try_compile` can reuse it.
- Finally it initializes per-config RC flags, constrains acceptable RC-specific flags via `CMAKE_RC_FLAG_REGEX`, sets a default object compilation rule, disables linker-information use, and marks the module as loaded.

## Dependencies
- Depends on `cmake_initialize_per_config_variable`, platform override modules, `CMAKE_RC_COMPILER`, and optional user rule overrides.

## Integration Points
- This data is consumed by generators when compiling `.rc` files into object files for Windows targets.
- The optional platform/compiler include lets toolchain-specific RC behavior override defaults.

## Risks
- The default compile rule is Windows-centric and assumes `/fo`; custom resource compilers may require an override file to work correctly.
- Incorrect `CMAKE_RC_FLAG_REGEX` filtering can drop target-specific compile flags silently.

## Test/Build Signals
- Positive signals are populated RC rule variables and successful `.rc` compilation in generated builds.
- Misconfiguration usually appears later as failed RC compile commands rather than immediate configure-time errors.
