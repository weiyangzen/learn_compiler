# Research: sources/cmake/Tests/Complex/CMakeLists.txt

## Purpose
defines part of the Complex regression fixture, a broad integration test that exercises many legacy and current CMake behaviors in one tree.

## Important APIs/Data Structures
- `cmake_minimum_required()` is used directly in this file and drives the fixture behavior.
- `project()` is used directly in this file and drives the fixture behavior.
- `set()` is used directly in this file and drives the fixture behavior.
- `string()` is used directly in this file and drives the fixture behavior.
- `message()` is used directly in this file and drives the fixture behavior.
- `function()` is used directly in this file and drives the fixture behavior.
- `_message()` is used directly in this file and drives the fixture behavior.
- `endfunction()` is used directly in this file and drives the fixture behavior.
- `set_property()` is used directly in this file and drives the fixture behavior.
- `macro()` is used directly in this file and drives the fixture behavior.
- `${ARGN}` is a key variable reference that ties this script to the surrounding build or test environment.
- `${value}` is a key variable reference that ties this script to the surrounding build or test environment.

## Control Flow
- Configuration iterates over lists of standards, configurations, or subcases to register multiple targets from one template.
- Conditional branches gate behavior on generator, platform, language availability, or compiler capability.

## Dependencies
- Includes `${Complex_SOURCE_DIR}/VarTests.cmake` from CMake’s module path or the local fixture tree.
- Includes `fileshouldnotbehere OPTIONAL` from CMake’s module path or the local fixture tree.
- References sibling or external path `)
separate_arguments(TEST_SEP)


#
# Include vars from a file and from a cache
#
if (EXISTS ${Complex_SOURCE_DIR}/VarTests.cmake)
  include(${Complex_SOURCE_DIR}/VarTests.cmake)
endif ()
include(fileshouldnotbehere OPTIONAL)
load_cache(${Complex_SOURCE_DIR}/Cache
           EXCLUDE
             CACHE_TEST_VAR_EXCLUDED
           INCLUDE_INTERNALS
             CACHE_TEST_VAR_INTERNAL)

load_cache(${Complex_SOURCE_DIR}/Cache READ_WITH_PREFIX foo CACHE_TEST_VAR2)
if(${fooCACHE_TEST_VAR2} MATCHES bar)
  message(` as an input artifact.
- References sibling or external path `)
endif()



#
# Specify include and lib dirs
# (BEFORE is for coverage)
#
include_directories(
  Library
)

include_directories(BEFORE
  ${Complex_BINARY_DIR}
)
include_directories(SYSTEM Library/SystemDir)

include_regular_expression(` as an input artifact.
- References sibling or external path `)

link_directories(
  ${Complex_BINARY_DIR}/Library
)

#
# check for SET CACHE FORCE
#
set(FORCE_TEST 1 CACHE STRING ` as an input artifact.
- References sibling or external path `
#   COMMAND /process/does/not/exist
#   OUTPUT_QUIET
#   ERROR_QUIET
#   RESULT_VARIABLE RESULT
#   )
# if(` as an input artifact.
- References sibling or external path `)

#
# Test FIND_LIBARY
# Create a dummy empty lib
#
configure_file(
  ${Complex_SOURCE_DIR}/Library/dummy
  ${Complex_BINARY_DIR}/Library/dummylib.lib
  COPYONLY)
if(CMAKE_C_COMPILER_ID STREQUAL ` as an input artifact.
- References sibling or external path `)
  configure_file(
    ${Complex_SOURCE_DIR}/Library/dummy
    ${Complex_BINARY_DIR}/Library/dummylib.l
    COPYONLY)
endif()
foreach (ext ${CMAKE_SHLIB_SUFFIX};.so;.a;.sl
         ${CMAKE_SHARED_LIBRARY_SUFFIX}.2
         ${CMAKE_STATIC_LIBRARY_SUFFIX}.2)
  configure_file(
    ${Complex_SOURCE_DIR}/Library/dummy
    ${Complex_BINARY_DIR}/Library/libdummylib${ext}
    COPYONLY)
endforeach ()

find_library(FIND_DUMMY_LIB
             dummylib
             PATHS
             ${Complex_BINARY_DIR}/Library DOC ` as an input artifact.
- References sibling or external path `)

find_library(FIND_DUMMY_LIB
             NAMES dummylib dummylib2
             PATHS
             ${Complex_BINARY_DIR}/Library DOC ` as an input artifact.
- References sibling or external path `)
  find_library(FIND_DUMMY_SHLIB_VERSIONED
               NAMES libdummylib${CMAKE_SHARED_LIBRARY_SUFFIX}.2
               PATHS ${Complex_BINARY_DIR}/Library
               DOC ` as an input artifact.

## Integration Points
- The file is one part of the larger Complex integration tree, so its real value comes from interactions with neighboring targets and generated files.

## Risks
- The fixture is sensitive to generator-, platform-, and toolchain-specific behavior, so small upstream changes can flip expectations even when the script is unchanged.
- String or path matching logic can become brittle if generated output formats change.
- External command execution introduces environment dependence through path resolution, exit codes, and tool availability.

## Test/Build Signals
- None beyond the file-local logic shown in this fixture.

