# Research: sources/cmake/Modules/Compiler/PGI-CXX.cmake

## Purpose
- Defines the compiler-family or language-specific configuration that CMake loads after identifying this compiler.
- Builds on shared behavior from `Compiler/PGI`.
- Extends common compiler macros with vendor or language overrides for flags, standards, dependency generation, IPO, or frontend-specific behavior.

## Important APIs/Data Structures
- Important variables set here include `CMAKE_CXX98_STANDARD_COMPILE_OPTION`, `CMAKE_CXX98_EXTENSION_COMPILE_OPTION`, `CMAKE_CXX98_STANDARD__HAS_FULL_SUPPORT`, `CMAKE_CXX_STANDARD_LATEST`, `CMAKE_CXX11_STANDARD_COMPILE_OPTION`, `CMAKE_CXX11_EXTENSION_COMPILE_OPTION`, `CMAKE_CXX11_STANDARD__HAS_FULL_SUPPORT`, `CMAKE_CXX14_STANDARD_COMPILE_OPTION`, `CMAKE_CXX14_EXTENSION_COMPILE_OPTION`, `CMAKE_CXX14_STANDARD__HAS_FULL_SUPPORT`, `CMAKE_CXX17_STANDARD_COMPILE_OPTION`, `CMAKE_CXX17_EXTENSION_COMPILE_OPTION`.
- Notable helper invocations include `__compiler_pgi(CXX)`, `__compiler_check_default_language_standard(CXX 12.10 98)`.

## Control Flow
- Configure-time execution is mostly straight-line: include shared modules, invoke vendor setup macros, then conditionally refine flags, standards, or generator-specific behavior.
- Main branches are controlled by conditions such as `CMAKE_CXX_COMPILER_VERSION VERSION_GREATER_EQUAL 12.10`, `CMAKE_CXX_COMPILER_VERSION VERSION_GREATER_EQUAL 13.10`, `CMAKE_CXX_COMPILER_VERSION VERSION_GREATER_EQUAL 15.7`, `CMAKE_CXX_COMPILER_VERSION VERSION_GREATER_EQUAL 17.1`.

## Dependencies
- Depends on CMake’s compiler-module loading order: compiler identification runs first, then this file sets `CMAKE_<LANG>_*` variables consumed by generators and platform modules.
- Direct module dependencies are `Compiler/PGI`.

## Integration Points
- Its outputs feed target compilation, linking, dependency scanning, precompiled headers, standard selection, or module support for this compiler family.

## Risks
- Because the file encodes vendor- and version-specific flags, stale thresholds or platform assumptions can produce miscompiles, unsupported options, or incorrect generator behavior.
- Conditional branches tied to environment variables, generator names, or simulated frontends are especially sensitive to untested host/toolchain combinations.

## Test/Build Signals
- The best signals are configure-time variable values, generated command lines, and whether sample targets build with the expected standards, dependency mode, or link behavior.
