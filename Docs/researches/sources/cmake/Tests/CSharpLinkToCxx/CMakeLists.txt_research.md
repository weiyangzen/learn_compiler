# Research: sources/cmake/Tests/CSharpLinkToCxx/CMakeLists.txt

## Purpose
defines the mixed-language build fixture used to verify how CMake drives C# and managed or native C++ targets together.

## Important APIs/Data Structures
- `cmake_minimum_required()` is used directly in this file and drives the fixture behavior.
- `project()` is used directly in this file and drives the fixture behavior.
- `string()` is used directly in this file and drives the fixture behavior.
- `add_library()` is used directly in this file and drives the fixture behavior.
- `target_compile_options()` is used directly in this file and drives the fixture behavior.
- `add_executable()` is used directly in this file and drives the fixture behavior.
- `target_link_libraries()` is used directly in this file and drives the fixture behavior.
- `${CMAKE_CXX_FLAGS}` is a key variable reference that ties this script to the surrounding build or test environment.
- `${CMAKE_CXX_FLAGS_DEBUG}` is a key variable reference that ties this script to the surrounding build or test environment.

## Control Flow
- Control flow is mostly declarative: CMake reads the file top to bottom and records the resulting targets and properties.

## Dependencies
- References sibling or external path `/EHsc` as an input artifact.
- The file sits beside related fixture inputs such as `cli.cpp`, `cli.hpp`, `cpp_native.cpp`, `cpp_native.hpp`, `cpp_static.cpp`.

## Integration Points
- It integrates with mixed-language target graphs where CMake must choose the right compile flags, references, and link language across C# and C++.

## Risks
- The fixture is sensitive to generator-, platform-, and toolchain-specific behavior, so small upstream changes can flip expectations even when the script is unchanged.

## Test/Build Signals
- Successful target generation and compilation are part of the expected pass condition for this fixture.

