# Research: sources/cmake/Modules/CMakeCommonLanguageInclude.cmake

## Purpose
This module factors out linker-flag cache initialization and platform-flag inheritance that are shared across multiple language information modules.

## Important APIs/Data Structures
- Appends environment `LDFLAGS` to `_INIT` linker flag variables.
- Initializes cache variables for executable, shared, module, and static linker flags.
- Sets backward-compatible alias `CMAKE_BUILD_TOOL` from `CMAKE_MAKE_PROGRAM`.
- Macro `_cmake_common_language_platform_flags(lang)` copies a broad set of C-platform defaults into another language if that language has not defined them itself.

## Control Flow
- Top-level code initializes common linker caches once.
- The macro performs many `if(NOT DEFINED ...)` copy-once assignments for PIC/PIE flags, runtime-path flags, soname flags, include flags, shared-module flags, and static/dynamic link flags.

## Dependencies
- No explicit includes.
- Assumes the C toolchain platform variables have already been populated and can serve as canonical defaults for other languages.

## Integration Points
- Included by `C`, `CXX`, `CUDA`, and other language information modules.
- Helps new languages bootstrap from existing C platform knowledge without repeating boilerplate.

## Risks
- Copying C defaults into other languages is pragmatic but can be wrong for languages with materially different driver behavior.
- Because assignments are conditional, include order affects whether specialized values win over inherited C values.

## Test/Build Signals
- No dedicated tests.
- Signal is consistent linker and platform flag initialization across multiple languages in generated projects.
