# Research: sources/cmake/Tests/CompatibleInterface/CMakeLists.txt

## Purpose
defines the compatible-interface property fixture used to verify transitive property evaluation across linked targets.

## Important APIs/Data Structures
- `cmake_minimum_required()` is used directly in this file and drives the fixture behavior.
- `project()` is used directly in this file and drives the fixture behavior.
- `include()` is used directly in this file and drives the fixture behavior.
- `set()` is used directly in this file and drives the fixture behavior.
- `add_library()` is used directly in this file and drives the fixture behavior.
- `set_property()` is used directly in this file and drives the fixture behavior.
- `add_executable()` is used directly in this file and drives the fixture behavior.
- `target_link_libraries()` is used directly in this file and drives the fixture behavior.
- `target_compile_definitions()` is used directly in this file and drives the fixture behavior.
- `generate_export_header()` is used directly in this file and drives the fixture behavior.

## Control Flow
- Custom commands add an extra build-time phase before the test harness inspects outputs.

## Dependencies
- Includes `GenerateExportHeader` from CMake’s module path or the local fixture tree.
- The file sits beside related fixture inputs such as `bar.cpp`, `empty.cpp`, `foo.cpp`, `iface2.cpp`, `iface2.h`.

## Integration Points
- It integrates with target-property propagation checks where compile definitions are synthesized from transitive interface properties.

## Risks
- The fixture is sensitive to generator-, platform-, and toolchain-specific behavior, so small upstream changes can flip expectations even when the script is unchanged.

## Test/Build Signals
- Successful target generation and compilation are part of the expected pass condition for this fixture.

