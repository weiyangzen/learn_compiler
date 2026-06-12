# Research: sources/cmake/Modules/Compiler/NVHPC-C.cmake

## Purpose
- Defines the compiler-family or language-specific configuration that CMake loads after identifying this compiler.
- Builds on shared behavior from `Compiler/PGI-C`, `Compiler/NVHPC`.
- Extends common compiler macros with vendor or language overrides for flags, standards, dependency generation, IPO, or frontend-specific behavior.

## Important APIs/Data Structures
- Important variables set here include `CMAKE_C_COMPILE_OPTIONS_EXPLICIT_LANGUAGE`, `CMAKE_C_COMPILE_OPTIONS_VISIBILITY`, `CMAKE_C17_STANDARD_COMPILE_OPTION`, `CMAKE_C17_EXTENSION_COMPILE_OPTION`, `CMAKE_C_STANDARD_LATEST`, `CMAKE_DEPFILE_FLAGS_C`, `CMAKE_C_DEPFILE_FORMAT`, `CMAKE_C_DEPENDS_USE_COMPILER`, `CMAKE_C_DEPENDS_EXTRA_COMMANDS`, `CMAKE_C23_STANDARD_COMPILE_OPTION`, `CMAKE_C23_EXTENSION_COMPILE_OPTION`.
- Notable helper invocations include `__compiler_nvhpc(C)`.

## Control Flow
- Configure-time execution is mostly straight-line: include shared modules, invoke vendor setup macros, then conditionally refine flags, standards, or generator-specific behavior.
- Main branches are controlled by conditions such as `CMAKE_C_COMPILER_VERSION VERSION_GREATER_EQUAL 20.11`, `CMAKE_C_COMPILER_VERSION VERSION_GREATER_EQUAL 21.07`, `CMAKE_C_COMPILER_VERSION VERSION_GREATER_EQUAL 26.3`.

## Dependencies
- Depends on CMake’s compiler-module loading order: compiler identification runs first, then this file sets `CMAKE_<LANG>_*` variables consumed by generators and platform modules.
- Direct module dependencies are `Compiler/PGI-C`, `Compiler/NVHPC`.

## Integration Points
- Its outputs feed target compilation, linking, dependency scanning, precompiled headers, standard selection, or module support for this compiler family.

## Risks
- Because the file encodes vendor- and version-specific flags, stale thresholds or platform assumptions can produce miscompiles, unsupported options, or incorrect generator behavior.
- Conditional branches tied to environment variables, generator names, or simulated frontends are especially sensitive to untested host/toolchain combinations.

## Test/Build Signals
- The best signals are configure-time variable values, generated command lines, and whether sample targets build with the expected standards, dependency mode, or link behavior.
