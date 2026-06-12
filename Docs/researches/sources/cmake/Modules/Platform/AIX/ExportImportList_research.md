# Research: sources/cmake/Modules/Platform/AIX/ExportImportList

## Purpose
AIX helper shell script that builds export/import lists by scanning object files or LLVM bitcode for externally visible symbols.

## Important APIs/Data Structures
Notable invoked helpers: `die`.

## Control Flow
It iterates over languages, ABIs, configs, paths, or discovered files to accumulate settings or emit repeated rules.

## Dependencies
Dependencies are minimal and mostly limited to CMake built-ins plus whatever shared module is included upstream/downstream.

## Integration Points
It participates in CMake’s platform loading pipeline, typically through `CMakeDetermineSystem`, `CMakeSystemSpecificInitialize`, compiler modules, or language-specific platform includes. CMake-generated AIX link commands invoke it to synthesize export lists before shared-library or executable-with-exports links.

## Risks
The module encodes niche platform conventions that are difficult to exercise in mainstream CI, so regressions may persist until users on that platform report them.

## Test/Build Signals
This file is mostly declarative, so the main build signal is whether downstream modules can include it without policy, variable, or command errors.
