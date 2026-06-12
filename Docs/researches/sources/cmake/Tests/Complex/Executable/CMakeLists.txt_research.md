# Research: sources/cmake/Tests/Complex/Executable/CMakeLists.txt

## Purpose
defines part of the Complex regression fixture, a broad integration test that exercises many legacy and current CMake behaviors in one tree.

## Important APIs/Data Structures
- `string()` is used directly in this file and drives the fixture behavior.
- `add_library()` is used directly in this file and drives the fixture behavior.
- `if()` is used directly in this file and drives the fixture behavior.
- `message()` is used directly in this file and drives the fixture behavior.
- `endif()` is used directly in this file and drives the fixture behavior.
- `set()` is used directly in this file and drives the fixture behavior.
- `link_libraries()` is used directly in this file and drives the fixture behavior.
- `set_source_files_properties()` is used directly in this file and drives the fixture behavior.
- `include_directories()` is used directly in this file and drives the fixture behavior.
- `add_executable()` is used directly in this file and drives the fixture behavior.
- `${COMPLEX_LIBS}` is a key variable reference that ties this script to the surrounding build or test environment.
- `${CMAKE_CURRENT_BINARY_DIR}` is a key variable reference that ties this script to the surrounding build or test environment.

## Control Flow
- Conditional branches gate behavior on generator, platform, language availability, or compiler capability.
- Custom commands add an extra build-time phase before the test harness inspects outputs.

## Dependencies
- Includes `Included.cmake` from CMake’s module path or the local fixture tree.
- References sibling or external path `${CMAKE_CURRENT_SOURCE_DIR}/A.cxx` as an input artifact.
- References sibling or external path `${CMAKE_CURRENT_SOURCE_DIR}/CMakeLists.txt;${CMAKE_CURRENT_SOURCE_DIR}/Included.cmake` as an input artifact.
- References sibling or external path `Executable/prebuild.txt` as an input artifact.
- References sibling or external path `Executable/prelink.txt` as an input artifact.
- References sibling or external path `Executable/postbuild.txt` as an input artifact.
- References sibling or external path `Executable/postbuild2.txt` as an input artifact.
- References sibling or external path `
  OBJECT_DEPENDS ${Complex_BINARY_DIR}/cmTestGeneratedHeader.h
)
set_target_properties(complex PROPERTIES COMPILE_FLAGS ` as an input artifact.
- References sibling or external path `)
add_custom_command(
  MAIN_DEPENDENCY ${Complex_SOURCE_DIR}/cmTestGeneratedHeader.h.in
  COMMAND ${CMAKE_COMMAND}
  ARGS -E copy ${Complex_SOURCE_DIR}/cmTestGeneratedHeader.h.in
               ${Complex_BINARY_DIR}/cmTestGeneratedHeader.h
  OUTPUT ${Complex_BINARY_DIR}/cmTestGeneratedHeader.h
  DEPENDS ${CMAKE_COMMAND}
)
target_sources(complex PRIVATE ${Complex_BINARY_DIR}/cmTestGeneratedHeader.h)

# Test creating an executable that is not built by default.
add_executable(notInAllExe EXCLUDE_FROM_ALL notInAllExe.cxx)
target_link_libraries(notInAllExe notInAllLib)

# Test user-value flag mapping for the VS IDE.
if(MSVC)
  set_target_properties(notInAllExe PROPERTIES
    LINK_FLAGS ` as an input artifact.

## Integration Points
- The file is one part of the larger Complex integration tree, so its real value comes from interactions with neighboring targets and generated files.

## Risks
- The fixture is sensitive to generator-, platform-, and toolchain-specific behavior, so small upstream changes can flip expectations even when the script is unchanged.

## Test/Build Signals
- Successful target generation and compilation are part of the expected pass condition for this fixture.

