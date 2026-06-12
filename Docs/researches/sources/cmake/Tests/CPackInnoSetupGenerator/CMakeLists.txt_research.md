# Research: sources/cmake/Tests/CPackInnoSetupGenerator/CMakeLists.txt

## Purpose
defines the packaging test fixture, including install rules, component metadata, and generator-specific configuration that CPack will consume.

## Important APIs/Data Structures
- `cmake_minimum_required()` is used directly in this file and drives the fixture behavior.
- `project()` is used directly in this file and drives the fixture behavior.
- `add_executable()` is used directly in this file and drives the fixture behavior.
- `file()` is used directly in this file and drives the fixture behavior.
- `install()` is used directly in this file and drives the fixture behavior.
- `set()` is used directly in this file and drives the fixture behavior.
- `include()` is used directly in this file and drives the fixture behavior.
- `cpack_add_install_type()` is used directly in this file and drives the fixture behavior.
- `cpack_add_component_group()` is used directly in this file and drives the fixture behavior.
- `cpack_add_component()` is used directly in this file and drives the fixture behavior.
- `${CMAKE_CURRENT_BINARY_DIR}` is a key variable reference that ties this script to the surrounding build or test environment.
- `${CMAKE_CURRENT_SOURCE_DIR}` is a key variable reference that ties this script to the surrounding build or test environment.

## Control Flow
- The configure step records install rules that CPack or `cmake --install` will replay later.

## Dependencies
- Includes `CPackComponent` from CMake’s module path or the local fixture tree.
- Includes `CPack` from CMake’s module path or the local fixture tree.
- References sibling or external path `https://www.example.com` as an input artifact.
- References sibling or external path `${CMAKE_CURRENT_SOURCE_DIR}/my_bitmap.bmp` as an input artifact.
- References sibling or external path `extras/empty` as an input artifact.
- References sibling or external path `my_file.txt` as an input artifact.
- References sibling or external path `${CMAKE_CURRENT_SOURCE_DIR}/Code.pas` as an input artifact.
- The file sits beside related fixture inputs such as `Code.pas`, `RunCPackVerifyResult.cmake`, `main.c`, `my_bitmap.bmp`, `my_file.txt`.

## Integration Points
- This file participates in a CPack regression fixture and is integrated through the generated installer or package metadata.

## Risks
- The fixture is sensitive to generator-, platform-, and toolchain-specific behavior, so small upstream changes can flip expectations even when the script is unchanged.

## Test/Build Signals
- Successful target generation and compilation are part of the expected pass condition for this fixture.
- Packaging or install-time output is part of the success criteria, not just compilation.

