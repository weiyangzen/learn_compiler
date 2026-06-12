# Research: sources/cmake/Modules/CMakeCXXInformation.cmake

## Purpose
This module is the C++ analogue of `CMakeCInformation.cmake`: it imports compiler/platform configuration, initializes flags and launchers, and defines fallback compile/archive/link rules for C++ targets.

## Important APIs/Data Structures
- Includes `CMakeLanguageInformation`.
- Loads `Compiler/<id>-CXX`, processor-specific platform modules, and system/compiler modules.
- Uses `CMAKE_CXX_ABI_FILES` when pointer size information is available.
- Initializes `CMAKE_CXX_FLAGS`, `CMAKE_CXX_STANDARD_LIBRARIES`, launcher variables, and core rule templates.
- Marks `CMAKE_VERBOSE_MAKEFILE` advanced and sets `CMAKE_CXX_USE_LINKER_INFORMATION`.

## Control Flow
- Selects platform output extension, normalizes GNU basename to `g++`, then layers compiler/platform includes.
- Re-includes the generic platform module if no C++-specific include provided language details.
- Applies user override modules before cache initialization.
- Fills missing shared-library, archive, compile-object, and link-executable templates with generic defaults.

## Dependencies
- Depends on `CMakeLanguageInformation.cmake` and `CMakeCommonLanguageInclude.cmake`.
- Reads optional `Compiler/` and `Platform/` modules.

## Integration Points
- Consumed by `enable_language(CXX)` and `try_compile` reloads.
- Provides the rule variables generators use for all native C++ target build steps.

## Risks
- Same override-order complexity as the C module.
- Environment `CXXFLAGS` and launcher env vars influence first-config cache state directly.
- Fallback to generic rules may mask incomplete platform support until build time.

## Test/Build Signals
- No direct tests.
- Signals are successful C++ language enablement and working generated compile/link command lines.
