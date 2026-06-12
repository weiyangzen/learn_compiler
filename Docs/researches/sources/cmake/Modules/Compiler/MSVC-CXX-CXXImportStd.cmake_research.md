# Research: sources/cmake/Modules/Compiler/MSVC-CXX-CXXImportStd.cmake

## Purpose
- Resolves standard-library module metadata needed for C++ `import std` support for the associated compiler/runtime combination.
- Translates toolchain-specific resource discovery into a normalized `CMAKE_CXX_STDLIB_MODULES_JSON` path or a descriptive import-std error message.

## Important APIs/Data Structures
- Key helpers/variables include `CMAKE_CXX_COMPILER_IMPORT_STD_ERROR_MESSAGE`, `CMAKE_CXX_STDLIB_MODULES_JSON`, `_msvc_module_metadata`, `_msvc_path`.

## Control Flow
- The entry function short-circuits when metadata is already known, then probes compiler or filesystem resources and either exports a module description path or an error string.

## Dependencies
- Depends on modern CMake commands such as `string(JSON)`, `cmake_path`, `execute_process`, or `file(READ/WRITE)` when those appear in the module.

## Integration Points
- Integrates with CMake’s C++ module scanning/import-std pipeline by publishing `CMAKE_CXX_STDLIB_MODULES_JSON` to the parent scope.
- The result shapes whether projects using `import std;` can configure successfully with this compiler/runtime pair.

## Risks
- Resource-file formats are vendor-specific and version-sensitive, so unrecognized schema revisions can disable import-std support even when the compiler ships modules.
- Path discovery relies on environment variables, compiler driver queries, or relative layout assumptions that can vary across installations.

## Test/Build Signals
- Success is visible when configure locates or synthesizes a modules JSON file and C++ module-aware targets can consume the standard library modules.
- Failure is intentionally reported through `CMAKE_CXX_COMPILER_IMPORT_STD_ERROR_MESSAGE`, which higher-level logic can surface to the user.
