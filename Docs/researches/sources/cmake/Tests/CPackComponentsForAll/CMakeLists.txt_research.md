# Research: sources/cmake/Tests/CPackComponentsForAll/CMakeLists.txt

## Purpose
defines the packaging test fixture, including install rules, component metadata, and generator-specific configuration that CPack will consume.

## Important APIs/Data Structures
- `cmake_minimum_required()` is used directly in this file and drives the fixture behavior.
- `project()` is used directly in this file and drives the fixture behavior.
- `include()` is used directly in this file and drives the fixture behavior.
- `add_library()` is used directly in this file and drives the fixture behavior.
- `add_executable()` is used directly in this file and drives the fixture behavior.
- `target_link_libraries()` is used directly in this file and drives the fixture behavior.
- `install()` is used directly in this file and drives the fixture behavior.
- `if()` is used directly in this file and drives the fixture behavior.
- `execute_process()` is used directly in this file and drives the fixture behavior.
- `endif()` is used directly in this file and drives the fixture behavior.
- `${CMAKE_INSTALL_LIBDIR}` is a key variable reference that ties this script to the surrounding build or test environment.
- `${CPACK_GENERATOR}` is a key variable reference that ties this script to the surrounding build or test environment.

## Control Flow
- Conditional branches gate behavior on generator, platform, language availability, or compiler capability.
- The configure step records install rules that CPack or `cmake --install` will replay later.

## Dependencies
- Includes `GNUInstallDirs` from CMake’s module path or the local fixture tree.
- Includes `CPack` from CMake’s module path or the local fixture tree.
- References sibling or external path `C/C++ header files for use with MyLib` as an input artifact.
- References sibling or external path `${CMAKE_INSTALL_LIBDIR}/inside_relocatable_two/depth_two/different_relocatable` as an input artifact.
- The file sits beside related fixture inputs such as `MyLibCPackConfig-AllInOne.cmake.in`, `MyLibCPackConfig-IgnoreGroup.cmake.in`, `MyLibCPackConfig-OnePackPerGroup.cmake.in`, `RunCPackVerifyResult.cmake`, `license.txt`.

## Integration Points
- This file participates in a CPack regression fixture and is integrated through the generated installer or package metadata.

## Risks
- The fixture is sensitive to generator-, platform-, and toolchain-specific behavior, so small upstream changes can flip expectations even when the script is unchanged.
- External command execution introduces environment dependence through path resolution, exit codes, and tool availability.

## Test/Build Signals
- Successful target generation and compilation are part of the expected pass condition for this fixture.
- Packaging or install-time output is part of the success criteria, not just compilation.

