# Research: sources/cmake/Modules/Internal/CMakeCommonLinkerInformation.cmake

## Purpose
This shared helper defines linker feature defaults that are common across language-specific linker-information modules.

## Important APIs/Data Structures
- Macro: `_cmake_common_linker_platform_flags(lang)`.
- ELF-only outputs: `CMAKE_<lang>_LINK_WHAT_YOU_USE_FLAG` and `CMAKE_LINK_WHAT_YOU_USE_CHECK`.

## Control Flow
The macro checks whether the executable format is `ELF`. If so, and the relevant variables are not already defined, it sets a linker flag that disables `--as-needed` for `LINK_WHAT_YOU_USE` analysis and configures the diagnostic tool command `ldd -u -r`.

## Dependencies
- Depends on `CMAKE_EXECUTABLE_FORMAT` and caller-selected language name.

## Integration Points
- Included by most non-ASM linker-information modules and invoked near the end of language linker setup.

## Risks
- The helper assumes ELF semantics and `ldd` availability; non-ELF platforms are intentionally skipped.
- Since it only sets defaults when variables are undefined, caller preconfiguration can change behavior significantly.

## Test/Build Signals
- On ELF platforms, after invocation the language-specific `LINK_WHAT_YOU_USE` flag variables should exist unless already preset.
