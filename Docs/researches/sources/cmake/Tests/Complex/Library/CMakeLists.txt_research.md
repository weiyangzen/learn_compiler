# Research: sources/cmake/Tests/Complex/Library/CMakeLists.txt

## Purpose
defines part of the Complex regression fixture, a broad integration test that exercises many legacy and current CMake behaviors in one tree.

## Important APIs/Data Structures
- `remove_definitions()` is used directly in this file and drives the fixture behavior.
- `set()` is used directly in this file and drives the fixture behavior.
- `add_executable()` is used directly in this file and drives the fixture behavior.
- `set_target_properties()` is used directly in this file and drives the fixture behavior.
- `aux_source_directory()` is used directly in this file and drives the fixture behavior.
- `remove()` is used directly in this file and drives the fixture behavior.
- `add_library()` is used directly in this file and drives the fixture behavior.
- `if()` is used directly in this file and drives the fixture behavior.
- `target_link_libraries()` is used directly in this file and drives the fixture behavior.
- `endif()` is used directly in this file and drives the fixture behavior.
- `${LibrarySources}` is a key variable reference that ties this script to the surrounding build or test environment.
- `${SharedLibrarySources}` is a key variable reference that ties this script to the surrounding build or test environment.

## Control Flow
- Conditional branches gate behavior on generator, platform, language availability, or compiler capability.
- Custom commands add an extra build-time phase before the test harness inspects outputs.

## Dependencies
- References sibling or external path `)
endif()

# Create static and shared lib of same name.
if(CMAKE_EXE_LINK_STATIC_CXX_FLAGS)
  add_library(CMakeTestLinkStatic STATIC TestLink.c)
  add_library(CMakeTestLinkShared SHARED TestLink.c)
  set_target_properties(CMakeTestLinkStatic CMakeTestLinkShared
    PROPERTIES OUTPUT_NAME CMakeTestLink)
endif()

#
# Attach pre-build/pre-link/post-build custom-commands to the lib.
# Each runs ${CREATE_FILE_EXE} which will create a file.
# The 'complex' executable will then test if this file exists and remove it.
#
add_dependencies(CMakeTestLibraryShared create_file)
message(` as an input artifact.
- References sibling or external path `)

add_dependencies(custom_target1 create_file)

#
# Extra coverage
#
set_source_files_properties(file2 PROPERTIES ABSTRACT 1)

install_files(/tmp .h ${Complex_BINARY_DIR}/cmTestConfigure.h)
install_files(/tmp .cxx ${Complex_BINARY_DIR}/cmTestConfigure.h)

# Test creating a library that is not built by default.
add_library(notInAllLib EXCLUDE_FROM_ALL notInAllLib.cxx)

# Create an imported target for if(TARGET) test in Executable dir.
# That test should not see this target.
add_library(LibImportedTarget UNKNOWN IMPORTED)

# Test generation of preprocessed sources.
if(` as an input artifact.
- The file sits beside related fixture inputs such as `TestLink.c`, `create_file.cxx`, `dummy`, `empty.h`, `file2.cxx`.

## Integration Points
- The file is one part of the larger Complex integration tree, so its real value comes from interactions with neighboring targets and generated files.

## Risks
- The fixture is sensitive to generator-, platform-, and toolchain-specific behavior, so small upstream changes can flip expectations even when the script is unchanged.

## Test/Build Signals
- Successful target generation and compilation are part of the expected pass condition for this fixture.

