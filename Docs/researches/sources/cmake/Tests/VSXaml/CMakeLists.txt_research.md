# Research: sources/cmake/Tests/VSXaml/CMakeLists.txt

## Purpose
- This CMake entrypoint defines the local build/test scenario for `sources/cmake/Tests/VSXaml/CMakeLists.txt` and declares how the listed sibling sources are compiled, packaged, or verified.

## Important APIs/Data Structures
- Key CMake commands used here include: `cmake_minimum_required()`, `project()`, `set_property()`, `set()`, `include_directories()`, `source_group()`, `add_executable()`.
- Important variables referenced in the script include: `CONTENT_FILES`, `ASSET_FILES`, `CMAKE_CURRENT_SOURCE_DIR`, `CONTENT_FILES`, `ASSET_FILES`, `ASSET_FILES`, `SOURCE_FILES`, `HEADER_FILES`, `RESOURCE_FILES`, `XAML_FILES`.

## Control Flow
- Configuration starts by declaring targets and their source lists, then attaches Visual Studio, WinRT, CLR, visibility, wrapping, or platform-specific properties based on the scenario.

## Dependencies
- Sibling inputs in the same directory indicate its local build context: `App.xaml.cpp`, `App.xaml.h`, `MainPage.xaml.cpp`, `MainPage.xaml.h`, `pch.cpp`, `pch.h`.
- The file directly references other listed paths or filenames such as `App.xaml.cpp`, `App.xaml.h`, `MainPage.xaml.cpp`, `MainPage.xaml.h`, `pch.cpp`, `pch.h`.

## Integration Points
- Integration is heavily tied to Visual Studio generator metadata and deployment/package settings rather than portable compiler behavior.

## Risks
- Generator-specific properties and string-matched expectations can become brittle when upstream project file formats or toolchain defaults change.
- Artifact discovery through globbing can produce false positives or ambiguous matches if multiple outputs are left in the package directory.

## Test/Build Signals
- A local FIXME comment indicates the scenario may no longer run in normal test coverage, so the file can drift unless explicitly re-enabled.
- Configure and generate success are baseline signals, followed by target compilation or packaging for the declared platform.
