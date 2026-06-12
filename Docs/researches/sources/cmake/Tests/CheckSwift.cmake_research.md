# Research: sources/cmake/Tests/CheckSwift.cmake

## Purpose
performs a script-level probe related to Swift support in the test harness.

## Important APIs/Data Structures
- `if()` is used directly in this file and drives the fixture behavior.
- `set()` is used directly in this file and drives the fixture behavior.
- `return()` is used directly in this file and drives the fixture behavior.
- `endif()` is used directly in this file and drives the fixture behavior.
- `message()` is used directly in this file and drives the fixture behavior.
- `file()` is used directly in this file and drives the fixture behavior.
- `project()` is used directly in this file and drives the fixture behavior.
- `else()` is used directly in this file and drives the fixture behavior.
- `execute_process()` is used directly in this file and drives the fixture behavior.
- `include()` is used directly in this file and drives the fixture behavior.
- `${_desc}` is a key variable reference that ties this script to the surrounding build or test environment.
- `${CMAKE_CURRENT_BINARY_DIR}` is a key variable reference that ties this script to the surrounding build or test environment.

## Control Flow
- The script launches an external tool, captures its outputs, and branches on the resulting exit code.

## Dependencies
- Includes `${CMAKE_CURRENT_BINARY_DIR}/CMakeFiles/CheckSwift/result.cmake
    OPTIONAL` from CMake’s module path or the local fixture tree.
- References sibling or external path `)
  message(STATUS ${_desc})

  file(REMOVE_RECURSE ${CMAKE_CURRENT_BINARY_DIR}/CMakeFiles/CheckSwift)

  file(WRITE ` as an input artifact.
- References sibling or external path `\${CMAKE_CURRENT_BINARY_DIR}/result.cmake\` as an input artifact.
- References sibling or external path `)
  endif()

  execute_process(WORKING_DIRECTORY
                    ${CMAKE_CURRENT_BINARY_DIR}/CMakeFiles/CheckSwift
                  COMMAND
                    ${CMAKE_COMMAND} . -G ${CMAKE_GENERATOR}
                                       -A ` as an input artifact.
- References sibling or external path `
                                       ${_D_CMAKE_GENERATOR_INSTANCE}
                  TIMEOUT
                    60
                  OUTPUT_VARIABLE
                    output
                  ERROR_VARIABLE
                    output
                  RESULT_VARIABLE
                    result)

  include(${CMAKE_CURRENT_BINARY_DIR}/CMakeFiles/CheckSwift/result.cmake
    OPTIONAL)
  # FIXME: Replace with message(CONFIGURE_LOG) when CMake version is high enough.
  if(CMAKE_Swift_COMPILER AND ` as an input artifact.
- References sibling or external path `)
    file(APPEND ${CMAKE_BINARY_DIR}${CMAKE_FILES_DIRECTORY}/CMakeOutput.log
      ` as an input artifact.
- References sibling or external path `)
  else()
    file(APPEND ${CMAKE_BINARY_DIR}${CMAKE_FILES_DIRECTORY}/CMakeError.log
      ` as an input artifact.
- The file sits beside related fixture inputs such as `.NoDartCoverage`, `BootstrapTest.cmake`, `CMakeBuildTest.cmake.in`, `CMakeCopyright.cmake`, `CMakeInstall.cmake`.

## Integration Points
- The file integrates locally with its sibling `CMakeLists.txt` or test script, which determines when it is built, run, or inspected.

## Risks
- The fixture is sensitive to generator-, platform-, and toolchain-specific behavior, so small upstream changes can flip expectations even when the script is unchanged.
- External command execution introduces environment dependence through path resolution, exit codes, and tool availability.

## Test/Build Signals
- Pass/fail is encoded through explicit `message(FATAL_ERROR ...)` assertions or nonzero external command results.

