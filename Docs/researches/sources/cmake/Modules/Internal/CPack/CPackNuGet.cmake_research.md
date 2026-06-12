# Research: sources/cmake/Modules/Internal/CPack/CPackNuGet.cmake

## Purpose
This is CPack’s internal NuGet package generator. It resolves NuGet-specific metadata, renders `.nuspec` content, invokes `nuget pack`, and collects generated `.nupkg` and optional `.snupkg` outputs.

## Important APIs/Data Structures
- Helper functions: `_cpack_nuget_debug`, `_cpack_nuget_debug_var`, `_cpack_nuget_variable_fallback`, `_cpack_nuget_variable_fallback_and_wrap_into_element`, `_cpack_nuget_deprecation_warning`, `_cpack_nuget_render_spec`, `_cpack_nuget_render_deps_group`, `_cpack_nuget_convert_tfm_to_frameworkname`, `_cpack_nuget_get_dotted_version`, `_cpack_nuget_make_files_tag`.
- Core inputs: `CPACK_NUGET_*`, `CPACK_PACKAGE_*`, group/component variables, target framework monikers.
- External tool: `NUGET_EXECUTABLE` found via `find_program(nuget)`.
- Outputs: `GEN_CPACK_OUTPUT_FILES` plus optional symbol-package files.

## Control Flow
The file refuses direct non-CPack use, defines helper functions for metadata fallback, XML element rendering, TFM conversion, and file-tag generation, then finds the `nuget` executable. It supports grouped packaging, monolithic ordinal packaging, and optional symbol packages. After rendering package spec content and invoking `nuget pack`, it glob-searches the temporary directory for `.nupkg` outputs and, if symbol packaging is enabled, `.snupkg` outputs, treating missing results as fatal.

## Dependencies
- Requires the `nuget` CLI.
- Depends on rich CPack NuGet metadata and on a staged package directory.
- Some logic depends on recognized Target Framework Monikers.

## Integration Points
- Internal to CPack’s NuGet generator.
- Consumes staged install trees and CPack metadata, then returns generated package filenames via `GEN_CPACK_OUTPUT_FILES`.

## Risks
- Unsupported or misspelled TFMs cause fatal errors during framework-name conversion.
- The generator is sensitive to `nuget pack` output location and CLI behavior.
- There is a mix of newer variables and deprecation-warning paths, so compatibility behavior can be subtle.

## Test/Build Signals
- Success yields one or more `.nupkg` files in `GEN_CPACK_OUTPUT_FILES` and optional `.snupkg` files for symbol packages.
- Failure signals include `NuGet executable not found`, `Nuget pack failed`, or missing generated package files in the temporary directory.
