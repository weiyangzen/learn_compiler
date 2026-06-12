# Research: sources/cmake/Modules/Compiler/Clang-CXX-CXXImportStd.cmake

## Purpose
Implements the Clang-specific helper that finds the standard-library `modules.json` metadata needed for experimental `import std` support.

## Important APIs/Data Structures
Public surface inside the compiler pipeline: `function(_cmake_cxx_find_modules_json)`. Important data are `CMAKE_CXX_STANDARD_LIBRARY`, `_clang_modules_json_impl`, `CMAKE_CXX_STDLIB_MODULES_JSON`, and `CMAKE_CXX_COMPILER_IMPORT_STD_ERROR_MESSAGE`.

## Control Flow
The function first determines whether the active standard library is `libc++` or `libstdc++`; unsupported libraries fail immediately. It then asks the compiler for the path to `<impl>.modules.json` via `-print-file-name=...`, normalizes the path into CMake form, and stores it for the caller. A final version gate rejects old LLVM releases that produced incompatible JSON for `libc++`.

## Dependencies
It depends on a Clang-like compiler understanding `-print-file-name`, on the standard library metadata file being installed alongside the toolchain, and on the outer import-std pipeline having already decided which standard library is in use.

## Integration Points
This file is called by `cmake_cxx_find_modules_json()` from `CMakeCommonCompilerMacros.cmake` after generator and experimental-feature checks have passed.

## Risks
The implementation is tightly coupled to specific library names and LLVM version behavior. Alternate standard libraries or partially installed toolchains fail hard by design.

## Test/Build Signals
Success is visible as a populated `CMAKE_CXX_STDLIB_MODULES_JSON`; failure returns a specific `CMAKE_CXX_COMPILER_IMPORT_STD_ERROR_MESSAGE` explaining why discovery stopped.
