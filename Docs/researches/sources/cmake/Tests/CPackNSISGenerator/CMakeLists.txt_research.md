# Research: sources/cmake/Tests/CPackNSISGenerator/CMakeLists.txt

## Purpose
defines the packaging test fixture, including install rules, component metadata, and generator-specific configuration that CPack will consume.

## Important APIs/Data Structures
- `cmake_minimum_required()` is used directly in this file and drives the fixture behavior.
- `project()` is used directly in this file and drives the fixture behavior.
- `add_executable()` is used directly in this file and drives the fixture behavior.
- `install()` is used directly in this file and drives the fixture behavior.
- `set()` is used directly in this file and drives the fixture behavior.
- `include()` is used directly in this file and drives the fixture behavior.
- `${PROJECT_SOURCE_DIR}` is a key variable reference that ties this script to the surrounding build or test environment.

## Control Flow
- The configure step records install rules that CPack or `cmake --install` will replay later.

## Dependencies
- Includes `CPack` from CMake’s module path or the local fixture tree.
- References sibling or external path `${PROJECT_SOURCE_DIR}\\\\install.ico` as an input artifact.
- References sibling or external path `${PROJECT_SOURCE_DIR}\\\\uninstall.ico` as an input artifact.
- The file sits beside related fixture inputs such as `RunCPackVerifyResult.cmake`, `header-icon.bmp`, `header-image.bmp`, `install.ico`, `main.cpp`.

## Integration Points
- This file participates in a CPack regression fixture and is integrated through the generated installer or package metadata.

## Risks
- The fixture is sensitive to generator-, platform-, and toolchain-specific behavior, so small upstream changes can flip expectations even when the script is unchanged.

## Test/Build Signals
- Successful target generation and compilation are part of the expected pass condition for this fixture.
- Packaging or install-time output is part of the success criteria, not just compilation.

