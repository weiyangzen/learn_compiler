# Research: sources/cmake/Tests/CSharpOnly/CMakeLists.txt

## Purpose
defines the mixed-language build fixture used to verify how CMake drives C# and managed or native C++ targets together.

## Important APIs/Data Structures
- `cmake_minimum_required()` is used directly in this file and drives the fixture behavior.
- `if()` is used directly in this file and drives the fixture behavior.
- `cmake_policy()` is used directly in this file and drives the fixture behavior.
- `endif()` is used directly in this file and drives the fixture behavior.
- `project()` is used directly in this file and drives the fixture behavior.
- `add_library()` is used directly in this file and drives the fixture behavior.
- `source_group()` is used directly in this file and drives the fixture behavior.
- `add_executable()` is used directly in this file and drives the fixture behavior.
- `target_link_libraries()` is used directly in this file and drives the fixture behavior.
- `add_custom_target()` is used directly in this file and drives the fixture behavior.

## Control Flow
- Conditional branches gate behavior on generator, platform, language availability, or compiler capability.
- Custom commands add an extra build-time phase before the test harness inspects outputs.

## Dependencies
- The file sits beside related fixture inputs such as `config_specific_main_debug.cs`, `config_specific_main_no_exist.cs`, `config_specific_main_not_debug.cs`, `csharponly.cs`, `empty.cs`.

## Integration Points
- It integrates with mixed-language target graphs where CMake must choose the right compile flags, references, and link language across C# and C++.

## Risks
- The fixture is sensitive to generator-, platform-, and toolchain-specific behavior, so small upstream changes can flip expectations even when the script is unchanged.

## Test/Build Signals
- Successful target generation and compilation are part of the expected pass condition for this fixture.

