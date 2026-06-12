# Research: sources/cmake/Modules/CheckPIESupported.cmake

## Purpose
Checks whether enabled language toolchains support PIE and NO_PIE link options and caches the result in language-specific internal variables used by executable PIC/PIE flows.

## Important APIs/Data Structures
Public API: `function(check_pie_supported)`. Important data are parsed options `OUTPUT_VARIABLE` and `LANGUAGES`, policy `CMP0083`, per-language cache variables `CMAKE_<lang>_LINK_PIE_SUPPORTED` and `CMAKE_<lang>_LINK_NO_PIE_SUPPORTED`, and linker-option variables like `CMAKE_<lang>_LINK_OPTIONS_PIE`.

## Control Flow
The function first enforces `CMP0083` being set to `NEW`, parses arguments, determines the language set from either `LANGUAGES` or the globally enabled languages, and suppresses probe chatter with `CMAKE_REQUIRED_QUIET`. For each supported language, it isolates the checks from project PIC state, runs `cmake_check_linker_flag()` for PIE and NO_PIE when the toolchain advertises possible support, otherwise writes negative cache entries directly, and optionally returns accumulated diagnostic output to the caller.

## Dependencies
Direct dependency: `Internal/CheckLinkerFlag`. It also depends on per-language compile and linker flag variables having already been populated by the compiler modules and language-enablement pipeline.

## Integration Points
Projects call this module before setting `POSITION_INDEPENDENT_CODE` on executables when they need link-time PIE handling, especially under policy-aware modern CMake flows.

## Risks
Policy state is a hard gate here, and cached negative results can linger after toolchain changes. Cross-language builds also depend on each compiler module correctly advertising `_CMAKE_<lang>_PIE_MAY_BE_SUPPORTED_BY_LINKER` and related option variables.

## Test/Build Signals
Per-language cache variables are the main output signal. Optional `OUTPUT_VARIABLE` text preserves the specific linker probe failure messages for logging.
