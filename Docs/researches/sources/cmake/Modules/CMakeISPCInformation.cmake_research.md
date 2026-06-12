# Research: sources/cmake/Modules/CMakeISPCInformation.cmake

## Purpose
This module defines the default compile and archive rules for ISPC after compiler discovery, along with its cache-initialized flags and launcher settings. It turns a found ISPC compiler into concrete generator command templates.

## Important APIs/data structures
Key variables are `CMAKE_ISPC_OUTPUT_EXTENSION`, `CMAKE_INCLUDE_FLAG_ISPC`, `CMAKE_ISPC_FLAGS[_<CONFIG>]`, `CMAKE_ISPC_STANDARD_LIBRARIES`, `CMAKE_ISPC_COMPILER_LAUNCHER`, `CMAKE_ISPC_ARCHIVE_CREATE`, `CMAKE_ISPC_ARCHIVE_APPEND`, `CMAKE_ISPC_ARCHIVE_FINISH`, `CMAKE_ISPC_COMPILE_OBJECT`, `CMAKE_ISPC_USE_LINKER_INFORMATION`, and `CMAKE_ISPC_INFORMATION_LOADED`.

## Control flow
The file chooses an object extension by host type, includes compiler- and platform-specific ISPC modules, seeds cache flags from `ISPCFLAGS`, initializes per-config cache entries, optionally imports a compiler launcher from the environment, and includes `CMakeCommonLanguageInclude`. It then defines default archive commands and the standard ISPC compile-object command, which emits both an object file and a generated header, and finally marks ISPC as not using linker-information parsing.

## Dependencies
Dependencies include earlier compiler-detection results, optional `Compiler/<ID>-ISPC` and `Platform/...-ISPC` files, `cmake_initialize_per_config_variable`, and `CMakeCommonLanguageInclude`. The compile rule also assumes the ISPC compiler supports `--emit-obj` and `-h <header>`.

## Integration points
Generators use the rule variables from this module to compile `.ispc` sources into objects and headers and to create static archives from the results. Higher-level target logic depends on these defaults unless platform files or users override them.

## Risks
The module assumes a relatively uniform ISPC command-line contract, so compiler-flag changes or wrappers can invalidate the default compile rule. Because linker-information parsing is disabled entirely, any downstream logic that expects native-language-style implicit link discovery must get that information elsewhere.

## Test/build signals
Success leaves populated ISPC flag caches and compile/archive rule variables. Failures usually surface during actual ISPC compilation when the emitted command template does not match the installed compiler's expected options or output behavior.
