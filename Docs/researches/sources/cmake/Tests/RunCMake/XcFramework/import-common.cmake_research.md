# Research: sources/cmake/Tests/RunCMake/XcFramework/import-common.cmake

## Purpose
Shared import/consume scenario for the exported XCFramework-aware package config. It resolves `mylib` with `find_package` and prints the selected target file path for log-based assertions.

## Important APIs/Data Structures
Uses `enable_language(C)`, `find_package(mylib REQUIRED)`, and `add_custom_target(print_loc ALL COMMAND ... $<TARGET_FILE:mylib>)`.

## Control Flow
The script enables C, resolves the package config, and registers a custom target that echoes the location of the imported library chosen for the active platform/build-tree or install-tree context.

## Dependencies
Depends on the package config emitted by the export scenarios and on generator-expression `$<TARGET_FILE:...>` resolution for imported targets.

## Integration Points
Included by several `import-*` wrapper files, whose expected stdout fixtures pin the chosen library path.

## Risks
The meaningful assertion is in the echoed path, so path-layout changes can break fixtures even when resolution is still semantically correct.

## Test/Build Signals
Build stdout should include a line of the form `mylib location: ...`, revealing which archive or framework CMake selected.
