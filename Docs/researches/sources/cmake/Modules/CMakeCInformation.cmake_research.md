# Research: sources/cmake/Modules/CMakeCInformation.cmake

## Purpose
`CMakeCInformation.cmake` finalizes the C language toolchain model after compiler detection. It imports compiler/platform-specific settings, applies user overrides, initializes cached flags, and fills default rule templates for compiling, archiving, and linking C targets.

## Important APIs/Data Structures
- Includes `CMakeLanguageInformation`.
- Loads optional `Compiler/<id>-C` and platform modules keyed by system, compiler id, basename, and processor.
- Applies `CMAKE_USER_MAKE_RULES_OVERRIDE` and `CMAKE_USER_MAKE_RULES_OVERRIDE_C`.
- Initializes `CMAKE_C_FLAGS`, `CMAKE_C_STANDARD_LIBRARIES`, launcher variables, and rule templates like `CMAKE_C_COMPILE_OBJECT` and `CMAKE_C_LINK_EXECUTABLE`.
- Uses `CMAKE_C_ABI_FILES` to re-include ABI-derived platform fragments when pointer size is known.

## Control Flow
- Selects `.o` or `.obj` by platform.
- Searches for compiler-specific, processor-specific, system-specific, and wrapper-specific modules in a layered fallback order.
- Re-includes the generic platform file when earlier includes did not provide language info.
- Initializes cache variables from `_INIT` values and environment variables before filling default rules.

## Dependencies
- Depends on `CMakeLanguageInformation.cmake` and `CMakeCommonLanguageInclude.cmake`.
- Reads optional `Compiler/` and `Platform/` modules.

## Integration Points
- Consumed by `enable_language(C)` and any later `try_compile` reload path.
- The configured rule variables are used by generators for all C target build steps.

## Risks
- Strong dependence on optional include ordering means subtle platform modules can override one another.
- Global environment variables like `CFLAGS` and launcher env vars feed directly into initial cache state.
- If ABI files are stale or mismatched, downstream rule behavior can inherit wrong assumptions.

## Test/Build Signals
- No direct tests in the file.
- Signals are successful C language enablement, populated cache entries, and usable default compile/link commands for generated targets.
