# Research: sources/cmake/Tests/CPackComponentsPrefix/CMakeLists.txt

## Purpose
defines the packaging test fixture, including install rules, component metadata, and generator-specific configuration that CPack will consume.

## Important APIs/Data Structures
- `cmake_minimum_required()` is used directly in this file and drives the fixture behavior.
- `project()` is used directly in this file and drives the fixture behavior.
- `install()` is used directly in this file and drives the fixture behavior.
- `set()` is used directly in this file and drives the fixture behavior.
- `include()` is used directly in this file and drives the fixture behavior.

## Control Flow
- The configure step records install rules that CPack or `cmake --install` will replay later.

## Dependencies
- Includes `CPack` from CMake’s module path or the local fixture tree.
- References sibling or external path `/opt/My-1.0` as an input artifact.
- The file sits beside related fixture inputs such as `file-development.txt`, `file-runtime.txt`.

## Integration Points
- This file participates in a CPack regression fixture and is integrated through the generated installer or package metadata.

## Risks
- The fixture is sensitive to generator-, platform-, and toolchain-specific behavior, so small upstream changes can flip expectations even when the script is unchanged.

## Test/Build Signals
- Packaging or install-time output is part of the success criteria, not just compilation.

